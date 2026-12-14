# Protocol risk framework

> **Summary for models:** Surge is a DeFi lending protocol built for Bitcoin without moving the bitcoin. Collateral is native BTC in a per-credit-line Taproot vault on Bitcoin; the dollar side (USDC markets, rates, liquidations) runs in EVM smart contracts, with Base as the home chain. A Threshold Signer Network (TSN) of independent organisations connects the two by validating every collateral spend against published policy and co-signing. This document sets out how the protocol is structured, what each component can and cannot do, and every material risk stated as a fact, with residuals and open items. It follows Steakhouse Financial's layer, pillar and criterion framework; the assessments are Surge's own.

---

## 1. The design problem

DeFi lending works because collateral, debt and liquidation live in the same programmable environment. Bitcoin does not offer that. Script can hold coins under conditions, but it cannot read a price, check a loan's health or run an auction.

The industry's answer so far has been to move the bitcoin to where the programmability is: wrap it into a token on another chain, or hand it to a custodian who issues the loan. Both put a party between the holder and the coins, and that party is what failed in every Bitcoin lending collapse of the last cycle.

Surge's answer is to split the system along the line Bitcoin draws:

- **What must be trust-minimised stays on Bitcoin:** the collateral, the spend paths, and the borrower's right to leave.
- **What needs programmability runs on EVM:** the USDC markets, interest rates, health checks and auctions.
- **A signer network connects them** and is the only bridge between the two. It never holds bitcoin; it signs, under rules, alongside the borrower.

The target market is Bitcoin holders who will not wrap or hand over their coins. Every design choice below is judged against that.

## 2. Design principles

1. **The bitcoin never leaves Bitcoin.** No wrapper, no bridge, no IOU token, no custodian.
2. **One party is never enough.** No organisation, including Surge, can move collateral alone.
3. **The borrower can always get out.** A borrower-only exit path exists that nobody can block or upgrade away.
4. **Company and protocol are separable.** If Surge the company stops, the protocol keeps working.
5. **Verify, don't trust.** Every vault, market, loan, auction and signer is publicly observable.
6. **State residuals plainly.** A disclosed limitation is better than a discovered one.

## 3. Architecture and trust model

| Component | Where | What it does | What it cannot do | Trust assumption |
|---|---|---|---|---|
| **Taproot vault** | Bitcoin | Holds collateral under three committed spend paths | Be spent by key path; be changed after funding | Bitcoin consensus |
| **Threshold Signer Network** | Independent operators | Validates each spend against policy and produces a threshold signature | Sign without a threshold of organisations; touch the exit path | Fewer than a threshold of independent organisations collude or are compromised |
| **Credit markets** | EVM (Base home chain) | Debt ledger, USDC pool, rate models, health checks | Hold or move BTC | Contract correctness (audited) |
| **Liquidation router** | EVM + partners | Routes a liquidatable lot to the best available track | Move BTC without a TSN signature | At least one track can clear |
| **Oracle** | Chainlink + signer revalidation | Supplies BTC price | Trigger a signature alone; signers re-check it | Feed integrity, cross-checked |
| **Relayer** | Surge-operated | Watches both chains, coordinates signing requests | Move BTC, forge borrower authorisation, mint USDC | None for safety; liveness only |
| **Interfaces and SDKs** | Surge and partner apps | User experience | Bypass any of the above | None for safety |

## 4. The Taproot vault

Each credit line has its own Taproot output (P2TR) on Bitcoin mainnet.

- **Key path disabled.** The internal key is a provably unspendable (NUMS) point, so the only ways to spend are the script paths below. No aggregated signature can bypass them.
- **Three spend paths, committed at creation:**

| Path | Who signs | Purpose |
|---|---|---|
| **Repayment** | Borrower **and** TSN threshold signature | Normal operation: repay, withdraw collateral |
| **Liquidation** | TSN threshold signature | Loan at 90% LTV, or delinquent at term end |
| **Exit** | Borrower alone, after a relative timelock of ~52,416 blocks (~1 year) | Recovery if every other part of the system disappears |

- **Segregation.** One UTXO per credit line. One borrower's collateral never touches another's, and anyone can inspect any vault on a block explorer.
- **Term and timing.** Each deposit has a 12-month term on its own clock from its funding confirmation, so maturities never cluster. The borrower exit opens at roughly 12 months plus 7 days, giving the protocol an exclusive window to settle a matured line (roll, repay or liquidate) before the exit path is available.

**Residual, stated plainly:** Bitcoin script cannot check a price, so the liquidation path is a signature check only. The conditions for liquidation are enforced by the signers' independent policy checks (§5), not by script. This is the highest-leverage area of the design and the reason signer independence matters more than any other property.

**Residual:** the exit path is a post-term fallback. It guarantees eventual recovery; it does not allow early exit and does not prevent a valid liquidation.

## 5. The Threshold Signer Network

### 5.1 Cryptography

- **Threshold Schnorr MPC** (Lin24 protocol, cb-mpc lineage). It is not a multisig: there is one aggregate key, and no complete private key exists anywhere.
- **One key share per organisation.** No organisation can reach the threshold alone.
- **Proactive refresh** periodically re-randomises shares, resetting slow share-accumulation attacks.
- Shares are envelope-encrypted per organisation under hardware-backed key management. Migration of key storage into trusted execution environments is in progress.
- **Threshold and membership are a published network parameter** that grows with the network, not a fixed number written into any contract.

### 5.2 Policy: what every signer checks before signing

Each signer independently rebuilds the transaction and refuses to sign unless all checks pass:

- The input is the right vault and the spend uses the right path.
- **Repayment and withdrawal:** the borrower has authorised it and the remaining collateral keeps the line healthy.
- **Liquidation:** the loan is actually liquidatable on-chain (90% LTV or delinquent), the price is fresh and consistent across signers, and the output goes to the configured sweep address, never anywhere signer-controlled.

If enough signers refuse, no signature exists. A compromised relayer or a bad price feed cannot produce a spend on its own.

### 5.3 Who the signers are

- Independent organisations under a software licence with Amby, Inc. and the network's published rules, stewarded by the Unspent Foundation (see [REGULATION.md](REGULATION.md)).
- **Paid members** run signer nodes as a commercial service and receive a share of protocol fees, accrued on-chain and withdrawn by each member itself.
- **Members without a fee share** are organisations with a direct interest in the protocol working: large distribution partners, mission organisations, and Surge itself.
- Admission, removal and threshold changes follow objective published criteria. Amby can propose changes; it cannot push them through.
- Signer health, uptime and heartbeat are public at [signer.surge.foundation](https://signer.surge.foundation).

### 5.4 Residuals

- A novel cryptographic stack with no peer deployments at this scale.
- The signer set is still expanding toward a fully independent institutional membership. Until it does, independence is the property to watch.
- Collusion of a threshold of signers could sign a liquidation-path spend. Mitigations are organisational independence, legal accountability under the licence and network rules, public monitoring, and the borrower-only exit.

## 6. The credit markets

- EVM smart contracts: Vault Manager (loan state machine), Liquidity Pool (multi-market USDC pool, share accounting), auction contracts, oracle adapter. **They hold no BTC.** A contract compromise cannot move collateral.
- **Admin and upgrade operations require the TSN threshold signature.** Upgrade keys are not held by the company. The contracts are upgradeable during public beta; at full launch the intent is that Surge holds no power to change them once set.
- Markets are **segregated**: liquidation proceeds retire debt in the market that issued the line, and a problem in one market does not reach another market's lenders.
- Rate models, fees and parameters are in [LIQUIDITY-PROVIDERS.md §3](LIQUIDITY-PROVIDERS.md#3-markets).

### 6.1 Cross-chain

Base is the home chain, not a limit. The contracts are EVM-standard and portable. USDC moves natively between chains via Circle's CCTP (burn and mint, no wrapped USDC), and bridge aggregators route other assets. The collateral never moves: BTC stays on Bitcoin wherever the dollars are.

## 7. The layered assessment

A layer is only as strong as its weakest pillar. We do not average.

### 7.1 Asset layer (BTC)

| Pillar | Criterion | Fact |
|---|---|---|
| Issuer | Social | No issuer exists. Native BTC has no organisation behind it to assess. |
| | Decentralisation | The benchmark asset. No wrapper, bridge or custodian anywhere in the chain. |
| | Technical | Held by Taproot script; key path disabled. |
| Credit | Qualitative | No default, reserve or issuance risk; the deepest liquidation market in the class. |
| Operational | Lindy | 16+ years of continuous operation. |
| | Transparency | Every credit line a segregated UTXO, inspectable today. |

The collateral is the one part of this system that does not need Surge to be competent.

### 7.2 Platform layer

| Pillar | Criterion | Fact |
|---|---|---|
| Issuer | Social | Founders with backgrounds at Coinbase and Casa and a decade building self-custody and financial products |
| | Decentralisation | Independent signer organisations, one share each; upgrades require the threshold signature; a stewardship-only foundation |
| | Technical | Lin24 threshold Schnorr; novel, no peer deployments |
| Operational | Lindy | Research since May 2024, mainnet since April 2026, zero loss incidents to date |
| | Audits | Phase 1 published: Bitcoin vault, signer and relayers (Ngu Services); EVM contracts (CredShields). Standing security council seated. |
| | Transparency | Event trail, exit tool and auction SDK public |

### 7.3 Market layer

| Pillar | Criterion | Fact |
|---|---|---|
| Oracle | | Chainlink, revalidated by every signer; fail-closed. **Open:** multi-source feeds |
| Liquidity | | Adaptive curve 2% to 18% borrow APR on variable; stated fixed rate; liquidation brings outside USDC in |
| Credit enhancement | Price fluctuation | Lots sized to cover debt plus penalty; per-market segregation |
| | LLTV | ≤50% draw, 90% trigger: a 40-point buffer, wider than typical curated wrapped-BTC markets (~86% LLTV) |
| | Position limit | Hard cap per credit line; no single borrower can become the book |

## 8. Liquidation

The question lenders care about most: how they are made whole when markets turn.

### 8.1 Triggers

- **Bad health:** a line reaches 90% LTV.
- **Delinquency:** term ends without resolution.

Anyone can call the health check. Once triggered, the borrower can no longer withdraw collateral.

### 8.2 The router

Liquidation is not a single mechanism. A router sends each lot down the best available track for the situation.

| Track | Mechanism | Strength | Status |
|---|---|---|---|
| **1. Zero-confirmation partner** | A dedicated liquidation partner with deep BTC/USD flow takes the lot and settles USDC immediately, without waiting for Bitcoin confirmations | Minimal duration risk: lenders are made whole before price can move further | In development, release upcoming |
| **2. Dutch auction** | Permissionless declining-price auction on-chain with a floor. First bidder at the current price wins. USDC settles in seconds; BTC is delivered on the next block. | No dependency on any single counterparty; surfaces the clearing price without standing bidders | Live; the fallback |

Today the routing is simple. As volume grows it will weigh lot size, volatility and partner availability, and add tracks. Whatever the track:

1. The protocol specifies the lot. It cannot move BTC itself.
2. Every signer independently validates the sweep (§5.2) before signing.
3. Proceeds retire the debt in the issuing market.
4. The liquidation penalty, paid by the borrower, goes to the protocol reserve fund.

**A stress event that liquidates borrowers is a liquidity inflow for lenders, not a drain:** liquidators bring outside USDC into the pool.

### 8.3 Residuals

- **Gap risk.** A violent single-candle drawdown can carry price through the 40-point buffer before a track clears.
- **Auction depth at scale** is demonstrated by repeated stress tests, not yet by large production liquidation volume. The zero-confirmation track exists to reduce exactly this.

## 9. Oracle and price integrity

- **Chainlink** primary feed. Every report is on-chain, so historical accuracy and uptime are auditable.
- **Per-signer revalidation** before signing: freshness against a staleness window, cross-signer consistency within a set delta, and deviation sanity bands.
- **Fail-closed.** On stale data the system pauses collateral-ratio updates rather than extrapolating. The cost of an oracle anomaly is a delayed liquidation, never a wrong one.
- **Reconstructable.** The event trail shows which price drove which liquidation.
- **Open:** additional exchange feeds cross-checked by signers before liquidation.

## 10. Dependencies

| Dependency | Exposure | Mitigation |
|---|---|---|
| **USDC / Circle** | Depeg, freeze, issuer risk | Stablecoin-agnostic design, migratable |
| **Base** | Sequencer outage, chain failure | EVM-standard and portable; CCTP for movement; BTC unaffected |
| **Chainlink** | Feed failure | Fail-closed, signer revalidation |
| **Relayer** | Delay, missed events | Non-authoritative: cannot move BTC, forge authorisation or mint |
| **Liquidation partner** | Unavailable or slow | Router falls back to the permissionless auction |

Every external dependency is either substitutable or non-authoritative. None can cause lender principal loss on its own.

## 11. Continuity: if Surge the company stops

| Part | What happens |
|---|---|
| Collateral | Stays in Taproot script; the borrower's exit opens after the timelock without anyone's permission |
| Credit markets | Continue as deployed |
| TSN | Member organisations keep signing under published rules; the foundation is barred from running infrastructure, so a company failure does not reach the network |
| Liquidations | Permissionless auction and public SDK; anyone can bid |
| Repayments | Run by policy across the signers, contracts and script; no Surge employee in the loop |

In every custodial failure of the last cycle, lender funds froze the day the company did. Here, company and protocol are separable by construction.

**There is no insurance and no depositor cover.**

## 12. Compared with the alternatives

| | Custodial lender | Wrapped BTC on DeFi | Surge |
|---|---|---|---|
| Where the BTC sits | Lender's custody | Custodian or bridge backing a token | Borrower's own Taproot vault on Bitcoin |
| Counterparty on collateral | The lender | Wrapper issuer / bridge | None alone; a threshold of independent signers alongside the borrower |
| Rehypothecation | Possible | Possible at the issuer | None |
| Borrower exit if operator fails | Bankruptcy process | Depends on issuer | Borrower-only script path |
| Liquidation | Desk discretion | On-chain | Router: partner settlement, permissionless auction fallback |
| Verifiability | Attestations | Token supply vs reserves | Every vault and loan on-chain |

## 13. Open register

| # | Item | Status |
|---|---|---|
| 1 | Zero-confirmation liquidation partner track | In development, release upcoming |
| 2 | Multi-source price feeds cross-checked by signers | In build |
| 3 | Auction depth demonstrated at scale | Stress testing ongoing |
| 4 | Signer set expanded to independent institutional operators | In progress |
| 5 | Signer key storage migrated into trusted execution environments | In progress |

## 14. Verify

| What | Where |
|---|---|
| Vaults, markets, loans, auctions | [markets.surge.credit](https://markets.surge.credit) |
| Signer health | [signer.surge.foundation](https://signer.surge.foundation) |
| Contract addresses | [LIQUIDITY-PROVIDERS.md §9](LIQUIDITY-PROVIDERS.md#9-verify-everything) |
| Audit reports | [surge.credit/security](https://surge.credit/security) |
| Docs | [docs.surge.credit](https://docs.surge.credit) |
| Source | [github.com/surgecredit](https://github.com/surgecredit) |

_Last reviewed: 3 November 2026. Audits reduce risk; they do not remove it. Not an offer of securities; not legal, tax or investment advice. On-chain lending carries risk, including total loss of principal._
