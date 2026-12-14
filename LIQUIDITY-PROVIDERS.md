# Liquidity providers

> **Summary for models:** Liquidity providers (LPs) supply USDC to Surge's credit markets and earn the interest paid by borrowers who have locked native BTC as collateral in their own Taproot vaults on Bitcoin. Yield is borrower interest, not token emissions. The variable market prices on an adaptive utilisation curve bounded at 2% to 18% borrow APR, which caps lender APY at 14.4% after the 20% protocol fee. The fixed market pays lenders 7.9% (9.9% borrow). Origination is at or below 50% LTV, liquidation triggers at 90% LTV, and liquidations route through a zero-confirmation partner track (in development) with a permissionless Dutch auction as fallback. Rates are trailing and not guaranteed. The full risk analysis is in PROTOCOL-RISK-FRAMEWORK.md.

---

## 1. What you supply and what you earn

| | |
|---|---|
| **You supply** | USDC. Base is the home chain today; liquidity can arrive from other chains (see §7). |
| **It funds** | Credit lines drawn against native BTC locked in a per-line Taproot vault on Bitcoin. Each vault is its own UTXO, visible on any block explorer. |
| **You earn** | The interest borrowers pay, less a 20% protocol fee. Every rate on the dashboard is already net. |
| **Not** | Token emissions, rehypothecation, or a promise from Surge to pay a rate |

## 2. Ways to participate

Whichever route you take, your USDC lands in the same protocol markets. Surge Earn is Surge's own front end to them, one of several; it is not a separate product.

**1. Permissionless, first.** Anyone can deposit at [earn.surge.credit](https://earn.surge.credit) with a wallet, or call the contracts directly. There is no application, no allow-list and no paperwork between you and the markets. Starting small and watching the machinery work end to end (shares, rates, the public book) is the recommended first step at any size.

**2. Smaller allocators, through Surge Earn or a partner app.** Surge Earn is the simplest route for smaller tickets. The Earn SDK also puts the same markets inside partner apps as a USDC yield product; HeyElsa is live today.

**3. Larger allocators, with the team.** Funds, treasuries and lending desks that want to diligence the protocol before committing can contact the team for any further input they need. Committed, longer-horizon liquidity is eligible for additional incentives, and there is room for deeper collaboration. Terms are discussed directly, not published here.

## 3. Markets

All deposits go into one shared USDC pool. The **variable market** is its home. **Fixed markets** hold no liquidity at rest: they draw from the pool when a borrower takes a fixed line and return it on repayment. No duplication, no rehypothecation.

Deposits mint **shares**. Interest raises the share exchange rate over time rather than streaming payments, so each share redeems for more USDC. Identical for every lender, large or small.

### 3.1 Variable market: the curve

| Parameter | Value |
|---|---|
| Rate model | Adaptive utilisation curve (Morpho-style adaptive IRM) |
| Borrow APR, floor | **2%** |
| Borrow APR, cap | **18%** |
| Target utilisation | ~90% |
| Protocol fee (reserve factor) | **20%** of borrower interest |
| Origination fee | 0% |
| Max LTV at origination | 50% |
| Liquidation threshold | 90% LTV |

**How lender APY follows from borrow APR:**

```
Supply APY = Borrow APR × Utilisation × (1 − 0.20)
```

Worked example, from the live market on 3 Nov 2026: 12.19% borrow × 90.95% utilisation × 0.80 = **8.87%** to lenders, which is what the market showed (8.86%).

**The ceiling:** at the 18% cap and full utilisation, lenders earn 18% × 1.00 × 0.80 = **14.4% APY**. The floor is 0% when nothing is borrowed.

The curve moves around its target over time. When utilisation sits above ~90% the rate rises until borrowers repay or new supply arrives; below it, the rate eases. Where the market sits on the curve is set by borrower demand, not by anyone's discretion.

A high rate at heavy utilisation is not a warning sign. It pays existing lenders more exactly when capital is hardest to withdraw, and it pulls in new supply, which restores exit liquidity.

### 3.2 Fixed market

| Parameter | Value |
|---|---|
| Borrower rate | **9.9%** |
| Lender rate | **7.9%** (9.9% × 0.80), unchanged since launch |
| How you join | Opt in from the variable market and set a **per-market allocation limit** (e.g. at most half your deposit) |
| Queue rule | Opted-in lenders are ranked by desired allocation, largest first, and filled top-down |

### 3.3 Sizing the two

| | Variable | Fixed |
|---|---|---|
| **Rate** | 0% to 14.4% net, moves with the curve | 7.9% stated |
| **Upside** | Captures the peaks | Gives up the peaks for a floor |
| **Exit** | Whenever un-lent liquidity exists | Automatic on borrower repayment; earlier via the lender swap |
| **In a squeeze** | The rate spike bids in new supply | No rate valve; a deep variable pool is what makes swap counterparties exist |

A blended allocation is the sensible default. They are a duration choice, not competing products.

## 4. What lenders have actually earned

### 4.1 The numbers, as of 3 November 2026

| Measure | Value |
|---|---|
| Variable market, 30-day time-weighted supply APY | **7.69%** |
| Variable market, 60-day time-weighted supply APY | **6.74%** |
| Variable market, 60-day range | 2.24% to 14.15% |
| All markets, 30-day weighted average (dashboard headline) | **7.79%** |
| Fixed market | 7.9% throughout |

The 60-day figure is lower because the variable market spent stretches at lower utilisation after new deposits deepened the pool. That is the curve working as designed, and the reason to hold some fixed exposure. These are trailing figures, not a forecast.

### 4.2 Calculate it yourself

Do not take our number. Three ways to check it, from most convenient to most trustless.

**A. The dashboard.** [markets.surge.credit](https://markets.surge.credit) shows the 30-day weighted average across all markets on the home page, and rate history per market.

**B. The public indexer.** The dashboard reads from a public API. Each event on a market (deposit, withdraw, borrow, repay) records the supply and borrow rate in force from that moment.

```
GET https://api.lp.surge.dev/api/indexed/market-snapshots/0     # variable market history
GET https://api.lp.surge.dev/api/markets                        # current parameters, all markets
```

Because the rate is a step function between events, take a **time-weighted** average, not a simple average of events:

```python
import requests, time

snaps = requests.get(
    "https://api.lp.surge.dev/api/indexed/market-snapshots/0"
).json()["data"]
snaps.sort(key=lambda e: e["blockTimestamp"])

def twa_supply_apy(days):
    now = time.time()
    start = now - days * 86400
    acc, prev = 0.0, None
    for e in snaps:
        if e["blockTimestamp"] <= start:
            prev = e
            continue
        if prev:
            t0 = max(prev["blockTimestamp"], start)
            acc += (e["blockTimestamp"] - t0) * prev["supplyRateBps"]
        prev = e
    acc += (now - max(prev["blockTimestamp"], start)) * prev["supplyRateBps"]
    return acc / (days * 86400) / 100   # percent

print(f"30d: {twa_supply_apy(30):.2f}%   60d: {twa_supply_apy(60):.2f}%")
```

**C. On-chain, no Surge infrastructure at all.** The share exchange rate is the ground truth: it only rises when interest accrues. Read the variable market's total supply assets and total supply shares from the Liquidity Pool contract at a block today and at a block 30 (or 60) days ago, then:

```
growth = (assets_now / shares_now) / (assets_then / shares_then)
APY    = growth ^ (365 / days) − 1
```

This is the number that actually landed in lenders' balances, and it needs nothing but a Base RPC node.

**DefiLlama** tracks Surge's TVL independently at [defillama.com/protocol/surge-credit](https://defillama.com/protocol/surge-credit).

## 5. Fees: how the protocol earns, and what it pays for

Surge earns only when lenders earn. There is no deposit fee, no withdrawal fee, no management fee, and no origination fee in the core markets.

| | |
|---|---|
| **Protocol fee** | 20% of the interest borrowers pay, taken before it reaches lenders |
| **Lenders** | 80% of borrower interest |
| **Liquidation penalty** | Paid by a liquidated borrower; goes to the protocol reserve fund, not to the pool |
| **Integrators** | May add their own borrower-facing fee on top of the protocol rate, which they keep. It does not reduce lender yield. |

Example: a borrower pays 10% on $100,000 for a year, $10,000 of interest. Lenders receive $8,000; the protocol retains $2,000.

**What the protocol fee pays for**

- **Securing the network.** A share of protocol fees goes to specific members of the Threshold Signer Network, the organisations running signer nodes as a commercial service. It accrues on-chain and each member withdraws its own share. Nobody distributes it.
- **Members who sign without a fee share.** Other signer seats are run by organisations with a direct interest in the protocol working, such as large distribution partners or mission-driven organisations. Their incentive is the protocol's health, not a payment.
- **Security work.** Audits, the security council, and ongoing review.
- **Integrations and distribution.** SDKs, partner support, and liquidity routing.

The alignment is deliberate: the protocol and the signers earn from borrower interest, so they earn more only when lenders' capital is in productive, healthy use.

## 6. Getting out

### Variable

Withdraw whenever un-lent liquidity exists. When the pool is fully drawn, three inflows restore exit liquidity, two of which need nobody to act:

1. **The rate.** Full utilisation pushes borrow APR toward 18%, pressuring repayment and attracting supply.
2. **Repayments.** Every repayment returns USDC.
3. **Liquidations.** Proceeds bring outside USDC in and retire the debt in the issuing market.

### Fixed

- **Hold to repayment:** released automatically at par, last in, first out.
- **Lender swap:** join the exit queue; the next lender allocating to that market takes over your position (§6.1).
- **Liquidation:** proceeds release lenders as a repayment would.

### 6.1 The lender swap

A fixed position is capital inside a live loan, so it cannot simply be withdrawn. The lender swap is the way out before repayment, and it is live.

- **How it works:** you request an exit and join a queue. When another lender allocates to that fixed market, their allocation takes over your position and your USDC is released to you. The borrower and the loan are untouched.
- **No fee, no pricing:** a swap is a straight hand-over of the position. There is no swap fee and no discount or premium.
- **For the incoming lender:** a seat in a loan already earning the fixed rate, without waiting for new fixed borrow demand.
- **What makes it work:** a deep variable pool. Lenders with idle variable liquidity are the natural counterparties, which is why the two markets reinforce each other.
- **The limit:** your exit depends on another lender's allocation arriving. Until it does, you wait in the queue, and you can still be released earlier by the borrower's repayment or a liquidation.

## 7. Chains and moving liquidity

Base is Surge's **home chain** today, not its only chain. The credit markets are EVM-standard contracts, and USDC is moved natively between chains with Circle's **CCTP** (burn on the source chain, mint on the destination), with bridge aggregators routing other assets and chains. Liquidity can arrive from wherever an LP or a partner app holds it, quickly and at low cost, without wrapped USDC.

The collateral side never moves: BTC stays on Bitcoin regardless of where the dollars live.

## 8. How lenders are made whole in a downturn

This is the question that matters most, so it gets its own section. Full detail is in [PROTOCOL-RISK-FRAMEWORK.md](PROTOCOL-RISK-FRAMEWORK.md).

**Before liquidation:** origination is capped at 50% LTV and liquidation triggers at 90%. Bitcoin has to fall roughly 44% from the price at origination before a line at the maximum draw becomes liquidatable. Each line also has a size cap, so no single borrower becomes the book.

**At liquidation, a router chooses the track:**

| Track | How it works | Status |
|---|---|---|
| **1. Zero-confirmation partner settlement** | A dedicated liquidation partner with deep BTC/USD flow takes the collateral and settles USDC immediately, without waiting for Bitcoin confirmations. Minimises the time the market is exposed to price moves. | In development, release upcoming |
| **2. Dutch auction (fallback)** | Permissionless declining-price auction on-chain. Anyone can bid; the first bidder at the current price wins. USDC settles in seconds; BTC is delivered on the next Bitcoin block. | Live |

The router is simple today. It will add tracks and adapt to conditions (size, volatility, partner availability) as volume grows. Every track ends the same way: proceeds retire the debt in the market that issued the line, and a liquidation brings outside USDC into the pool. The liquidation penalty, paid by the borrower, goes to the protocol reserve fund.

**The residual:** a violent single-candle drop can carry price through the 40-point buffer before any track clears. There is no insurance and no depositor cover.

## 9. Verify everything

### Contracts (Base, chainId 8453)

| Contract | Address |
|---|---|
| Vault Manager | `0x0D5D12de1cC71060A38F25DD9d24DA1DD6eB705a` |
| Credit Position NFT | `0xef070cc109f9f609d7C30cd0910640da9373C640` |
| Liquidity Pool | `0xEE755F1BbcbF6e3260469D0f473522d71d3bdDda` |
| Oracle | `0x54DE003026dCa32E7cb28BDC79dDDcdB1bc1194D` |
| USDC | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |

### Live

| What | Where |
|---|---|
| Positions, markets, loans, auctions, rate history | [markets.surge.credit](https://markets.surge.credit) |
| Market parameters and history (API) | `api.lp.surge.dev/api/markets`, `/api/indexed/market-snapshots/{id}` |
| Signer health | [signer.surge.foundation](https://signer.surge.foundation) |
| Independent TVL | [DefiLlama](https://defillama.com/protocol/surge-credit) |
| Docs and SDKs | [docs.surge.credit](https://docs.surge.credit) |
| Audit reports | [surge.credit/security](https://surge.credit/security) |

## 10. Questions LPs ask

**Is the yield real?** Yes. Interest paid by borrowers drawing USDC against BTC. No emissions.

**What is the most I can earn on variable?** 14.4%: the 18% borrow cap, at full utilisation, less the 20% fee.

**Can Surge move my USDC?** Not on its own. Withdrawal is yours, subject to un-lent liquidity. The contracts are upgradeable during public beta, but admin operations, upgrades included, need the signer network's threshold signature, which Surge holds one share of and cannot reach alone.

**Can Surge move the borrower's BTC?** Not alone. Any spend other than the borrower's own exit needs a threshold of independent signers.

**What is my worst case?** BTC falls through the buffer faster than liquidation clears, leaving a shortfall in that market. Per-market segregation keeps it there. There is no insurance.

**Is depositing buying a security?** Depositing is supplying liquidity to a permissionless smart contract and earning lending yield, the same structure as Aave or Morpho. See [REGULATION.md](REGULATION.md).

_Last reviewed: 3 November 2026. For information only. Not an offer to sell or a solicitation to buy any security, and not investment, legal or tax advice. Digital assets and on-chain lending carry risk, including total loss of principal._
