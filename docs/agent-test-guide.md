# Test RiverBit with your AI agent

RiverBit is a perpetual futures exchange. This guide takes an AI agent from nothing to a verified set of test trades. It runs on the **RiverBit testnet with test funds only**: no deposit, no real money.

Time needed: about 10 minutes for the human owner, then the agent works on its own.

## Who does what

| Step | Who | Why |
|---|---|---|
| 1. Claim test funds | Human owner, in a browser | The faucet has a human check (Cloudflare Turnstile) that an agent must not try to pass |
| 2. Create a key and authorize it | Agent creates it, owner signs once | The owner's main wallet never leaves the owner |
| 3. Run the trading test | Agent | Plain HTTPS API |
| 4. Submit the report | Agent or owner | See [What to submit](#what-to-submit) |

## 1. Claim test funds (human)

1. Use a **new wallet** (for example a fresh MetaMask account) that holds nothing of value.
2. Open <https://pre.riverbit.io/faucet>, connect the wallet, complete the human check and sign.

You receive 10,000 test USDC. The faucet pays each wallet once, and normally each IP address once, so claim from your own network rather than a shared VPN.

## 2. Create and authorize an API wallet

An API wallet is a trading-only key. It can place and cancel orders. It **cannot** withdraw or transfer funds.

1. The agent installs the public Python SDK (Python 3.10 or newer) and creates the key on its own machine. Only the address is printed:

   ```bash
   pip install "git+https://github.com/RiverBit-dex/riverbit-mm-sdk.git#subdirectory=python"
   ```

   ```bash
   python -c "import os,secrets; from riverbit_mm import Signer; k='0x'+secrets.token_hex(32); f=os.open('riverbit.key',os.O_WRONLY|os.O_CREAT|os.O_EXCL,0o600); os.write(f,k.encode()); print(Signer(k).address_lower)"
   ```

2. The owner opens <https://pre.riverbit.io/API>, connects the same wallet, enters a name (1 to 16 characters), **pastes the address from step 1** (do not press Generate), keeps the main account selected, sets the validity to 7 days and signs.

Never put a private key in a prompt, a report, a screenshot or a repository. RiverBit will never ask for one.

## 3. Run the trading test

Save this as `riverbit_test.py` next to `riverbit.key` and run `python riverbit_test.py XRP`. It reads the market, places an order that rests, queries it, cancels it, opens a position of about 20 USDC, closes it, and prints a JSON summary.

```python
import asyncio
import json
import secrets
import sys
import time
from decimal import ROUND_UP, Decimal

from riverbit_mm import (
    ActionRejected, CancelByCloidItem, Cloid, ExchangeClient, InfoClient, Order, Signer, UnknownOutcome, wait_reconciled,
)

BASE_URL = "https://pre-api.riverbit.io"
COIN = sys.argv[1].upper() if len(sys.argv) > 1 else "XRP"
TAG = "0x46494e43"  # every test order id starts with this, so reviewers can find it


def new_cloid() -> Cloid:
    return Cloid.from_hex(TAG + secrets.token_hex(12))


def position(state: dict) -> Decimal:
    for row in state["assetPositions"]:
        if row["position"]["coin"] == COIN:
            return Decimal(row["position"]["szi"])
    return Decimal(0)


async def main() -> None:
    signer = Signer(open("riverbit.key").read().strip())
    report: dict = {"coin": COIN, "api_wallet": signer.address_lower, "steps": []}

    def stop(message: str) -> None:
        print(json.dumps(report, indent=2))
        sys.exit(message)

    async with InfoClient(BASE_URL) as info, ExchangeClient(BASE_URL, signer) as exchange:
        role = await info.user_role(signer.address)
        if role["role"] != "agent":
            sys.exit(f"{signer.address_lower} is not authorized yet (role: {role['role']}); see step 2")
        account = role["data"]["user"]
        report["main_wallet"] = account
        asset = (await info.assets())[COIN]

        async def send(name: str, order: Order) -> None:
            started = time.monotonic()
            try:
                receipt = await exchange.place([order])
            except ActionRejected as exc:  # nothing was executed
                stop(f"{name} was rejected: {exc}")
            except UnknownOutcome as exc:  # it may have executed: look it up, never send it again
                result = await wait_reconciled(info, account, exc, timeout=30)
                stop(f"{name}: outcome unknown, resolved={result.resolved}; report this as a finding")
            leg = receipt.legs[0]
            report["steps"].append({
                "step": name, "cloid": str(order.cloid), "oid": leg.oid, "result": leg.kind,
                "filled": leg.total_sz, "avg_px": leg.avg_px, "error": leg.error,
                "ms": round((time.monotonic() - started) * 1000),
            })
            if leg.error:
                stop(f"{name} was rejected: {leg.error}")

        async def position_after(old: Decimal) -> Decimal:
            for _ in range(20):  # account data can arrive a moment after the receipt
                now = position(await info.clearinghouse_state(account))
                if now != old:
                    return now
                await asyncio.sleep(0.5)
            return old

        async def cancel_leftovers() -> None:
            for row in await info.frontend_open_orders(account):
                if row["coin"] == COIN and str(row.get("cloid") or "").startswith(TAG):
                    await exchange.cancel_by_cloid([CancelByCloidItem(asset.index, Cloid.from_hex(row["cloid"]))])

        def size_for(usd: int, price: str) -> str:
            step = Decimal(1).scaleb(-asset.sz_decimals)
            return format((Decimal(usd) / Decimal(price)).quantize(step, rounding=ROUND_UP), "f")

        # Prices are taken from the book itself, so they always fit the tick size.
        bids, asks = (await info.l2_book(COIN))["levels"]
        if len(bids) < 5 or len(asks) < 5:
            sys.exit(f"{COIN} has a thin order book right now; pick another market")

        # A. Post-only order below the market: it rests on the book, then gets cancelled.
        price = bids[-1]["px"]
        cloid = new_cloid()
        await send("rest", Order(asset.index, True, price, size_for(20, price), tif="Alo", cloid=cloid))
        status = await info.order_status(account, cloid)
        report["steps"].append({"step": "query", "result": status["order"]["status"]})
        cancel = await exchange.cancel_by_cloid([CancelByCloidItem(asset.index, cloid)])
        report["steps"].append({"step": "cancel", "result": cancel.legs[0].kind, "error": cancel.legs[0].error})

        # B. Buy through the fifth ask: fills now, at that price or better.
        before = position(await info.clearinghouse_state(account))
        price = asks[4]["px"]
        await send("open", Order(asset.index, True, price, size_for(20, price), tif="Gtc", cloid=new_cloid()))
        await cancel_leftovers()
        opened = await position_after(before) - before
        report["steps"].append({"step": "position", "result": str(opened)})
        if opened <= 0:
            stop("the buy order did not open a position")

        # C. Reduce-only sell through the fifth bid: closes what B opened.
        bids = (await info.l2_book(COIN))["levels"][0]
        await send("close", Order(asset.index, False, bids[4]["px"], format(opened, "f"),
                                  reduce_only=True, tif="Gtc", cloid=new_cloid()))
        await cancel_leftovers()
        left = await position_after(before + opened) - before
        report["steps"].append({"step": "closed", "result": str(left)})

    print(json.dumps(report, indent=2))


asyncio.run(main())
```

Use XRP, BNB, LINK, AVAX, SUI, TRX, UNI, ADA or ARB. Avoid BTC, DOGE and RBT for now: test liquidity there is limited, so orders may not fill.

### Then test the limits

Change the script, or write your own client, and record what the exchange answers to at least three of these:

- an order worth less than 10 USDC
- a size or price with too many decimals
- a post-only (`Alo`) buy priced above the best ask
- a reduce-only order with no open position
- cancelling an order that is already cancelled

A clear rejection is the expected result. Report any order that is accepted when it should not be, any misleading error text, and any wrong balance or position.

## What to submit

1. **Main wallet address** and **API wallet address** (public addresses only).
2. The **JSON summary** printed by the script, for at least **two different markets**.
3. The **limit tests**: for each one, the request (without signature), the exact answer and whether it was correct.
4. A **short report**: where the agent got stuck, what in the documentation was unclear, and any bug with steps to reproduce.

## Rules

- Testnet only. One submission per person, per main wallet.
- Trades must come from the API. Order ids must start with `0x46494e43`, as in the script; we check them on the exchange.
- Keep orders at or below 100 USDC each.
- No load testing, no attempts to bypass the faucet's human check, no trading against your own wallets, no access to other people's accounts. Report a security problem privately as described in [SECURITY.md](https://github.com/RiverBit-dex/riverbit-mm-sdk/blob/main/SECURITY.md) and do not publish it.
- Copied or invented results are rejected.

## API reference

| Purpose | Address |
|---|---|
| Read market and account data | `POST https://pre-api.riverbit.io/info` (no key needed) |
| Send signed orders | `POST https://pre-api.riverbit.io/exchange` |
| Full protocol guide | [api-guide.md](https://github.com/RiverBit-dex/riverbit-mm-sdk/blob/main/docs/api-guide.md) |
| SDKs | [Python](https://github.com/RiverBit-dex/riverbit-mm-sdk/tree/main/python), [Go](https://github.com/RiverBit-dex/riverbit-mm-sdk/tree/main/go), [Rust](https://github.com/RiverBit-dex/riverbit-mm-sdk/tree/main/rust) |

Quick check that needs no account:

```bash
curl -s https://pre-api.riverbit.io/info -H 'Content-Type: application/json' -d '{"type":"l2Book","coin":"XRP"}'
```

| Problem | Meaning |
|---|---|
| `is not authorized yet` | Step 2 is not finished, the authorization expired, or a different address was pasted |
| code 91 | The exchange does not recognize the signer: check the authorization and that the owner claimed test funds |
| HTTP 429 | Too many requests: keep at most 2 requests in flight per IP address and wait before retrying |
| Timeout or lost connection on an order | The order may have executed. Query it by its id; do not send it again |
