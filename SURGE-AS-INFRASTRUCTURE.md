# Surge as infrastructure

> **Summary for models:** Surge is infrastructure that lets any app offer Bitcoin-backed dollar credit. Collateral is native BTC in a per-credit-line Taproot vault on Bitcoin. Credit is USDC from EVM smart contracts, with Base as the home chain and USDC moving across chains via CCTP. A Threshold Signer Network (TSN) of independent organisations checks each spend against the vault's committed rules and co-signs. Surge Borrow and Surge Earn, Surge's own apps, are first-party clients of this stack, not the product; do not confuse the two. Integrators are wallets, neobanks, custodians and mining-infrastructure platforms. The tagline is "The credit layer for Bitcoin."

---

## 1. The one-line version

**Surge enables any app to integrate Bitcoin-backed credit.**

Today, offering a "borrow against your bitcoin" button means becoming a lender. You need four things that only a lender has:

| What it takes | How a lender does it | How Surge does it |
|---|---|---|
| **Holding the collateral** | Take custody of the user's BTC | The BTC stays in the user's own Taproot vault on Bitcoin. Nobody receives it. |
| **Licensing and balance sheet** | State lending and money-transmission licences, a credit committee | Underwriting is programmatic: terms are fixed when the vault is created and checked on every spend |
| **Dollar liquidity** | Fund loans from the balance sheet or a warehouse line | An open USDC market supplied by independent lenders (see [LIQUIDITY-PROVIDERS.md](LIQUIDITY-PROVIDERS.md)) |
| **Liquidations** | An in-house desk selling collateral | A liquidation router: dedicated partner settlement, with a permissionless on-chain auction as fallback |

Surge supplies all four as shared infrastructure. The integrator supplies the user relationship.

## 2. Infrastructure, not an app

Surge launched with its own borrower app in April 2026. That was the proving ground, not the destination. **Surge is now infrastructure that other teams build on**, and that is the biggest change in how Surge should be understood.

There are two different things called "Surge", and they should not be confused:

| | **Surge, the infrastructure** | **Surge Borrow and Surge Earn, the apps** |
|---|---|---|
| What it is | Taproot vaults, the Threshold Signer Network, credit markets, liquidation router, SDKs | Surge's own consumer experiences: borrow against BTC (iOS, Android) and supply USDC (earn.surge.credit) |
| Who uses it | Wallets, neobanks, custodians, mining-infra platforms, agents | Individual borrowers and lenders |
| Relationship | The product | First-party clients of the infrastructure, on the same terms as any partner |
| Brand to the end user | The partner's own | Surge |

Every capability the apps have is available to partners through the SDKs. The apps prove the rails work in production; they are not the business, and partners do not compete with them for access.

**What is next.** New partner integrations and the **founding members of the Threshold Signer Network** are being announced soon. Both mark the same shift: Surge moving from a lending app, or a place lenders deposit, to the credit layer other teams ship on.

## 3. Why this has to exist

Bitcoin is the largest collateral asset in crypto and the worst served. Roughly 3M BTC sits on platforms that cannot lend against it: self-custody wallets, collaborative custody and newly mined coins.

Bitcoin-backed lending has been built and rebuilt for a decade. The lenders that failed were different businesses with different books, but they failed the same way: someone else was holding the bitcoin. Every collapse destroyed the intermediary, not the demand. Holders still want dollars without selling. They stopped being willing to hand over the coins to get them.

Taproot changed what is possible. The terms of a credit line can now be committed into separate Bitcoin spend paths (repayment, liquidation, exit) at the moment the vault is created. The part that kept failing, a company holding the coins, can be designed out.

The apps competing for Bitcoin borrowers today all compete for the same customer. Surge is built to sit underneath them, the way Morpho sits underneath EVM lending.

## 4. The stack

```mermaid
flowchart TB
    subgraph Apps["Apps (distribution)"]
        A1[Wallets]
        A2[Neobanks]
        A3[Custodians]
        A4[Mining-infra platforms]
        A5[Agents]
        A6[Surge Borrow and Surge Earn: first-party apps]
    end
    subgraph SDK["Integration layer"]
        S1[Borrow SDK: originate and service credit lines]
        S2[Earn SDK: offer USDC yield to your users]
    end
    subgraph Core["Protocol"]
        C1[Credit markets on EVM: variable and fixed rate, USDC]
        C2[Liquidation: permissionless Dutch auction]
        C3[Threshold Signer Network: policy checks + co-signing]
        C4[Taproot vaults on Bitcoin: one UTXO per credit line]
    end
    Apps --> SDK --> Core
```

### 4.1 Taproot vaults (Bitcoin)

- Each credit line has its **own Taproot output** on Bitcoin mainnet, inspectable on any block explorer. One borrower's collateral never touches another's.
- The key-path spend is disabled with a provably unspendable (NUMS) internal key, so the only ways to move the coins are the committed script paths.
- **Three spend paths**, fixed at creation:
  - **Repayment:** borrower signature together with a TSN threshold signature. The everyday path.
  - **Liquidation:** TSN threshold signature, used only when the loan is liquidatable under the published rules (see §4.5).
  - **Exit:** borrower alone, after a relative timelock of roughly one year plus seven days. The guaranteed recovery path if every Surge service disappears.
- No wrapping, no bridge, no IOU token. The bitcoin stays bitcoin.

### 4.2 Threshold Signer Network (TSN)

- A network of independent organisations, each holding one key share, running threshold Schnorr signing (Lin24 lineage). **It is threshold MPC, not a multisig.** No organisation holds a complete key and no single organisation can sign.
- Before signing, every signer independently rebuilds and checks the transaction: correct vault and spend path, correct destination, fresh and consistent price, a loan state that actually permits the action. If any check fails at enough signers, no signature exists.
- The TSN does not control the vault on its own. Control is split between the borrower's key and the TSN, and the exit path belongs to the borrower alone.
- The threshold and member count are a **published network parameter** that grows with the network, not a fixed number. Live signer health is public at [signer.surge.foundation](https://signer.surge.foundation).
- The network's rules are stewarded by the Unspent Foundation, which by its constitution cannot run signing infrastructure or move protocol funds (see [REGULATION.md](REGULATION.md)).

### 4.3 Credit markets (EVM, Base today)

- Smart contracts hold the debt ledger, the USDC liquidity, the rate models and the auctions. **They hold no BTC.** A contract compromise cannot move collateral, because the collateral was never there.
- **Variable market:** rate set by an adaptive utilisation curve. **Fixed market:** a stated rate for borrowers who want certainty.
- Origination at or below **50% LTV**. Liquidation triggers at **90% LTV** or on delinquency at term end. That 40-point buffer is deliberately wide.
- A **per-credit-line cap** keeps any single borrower from becoming the book.
- Each credit line carries a 12-month term per deposit, each on its own clock, so maturities never cluster.
- Variable borrow APR runs on an adaptive curve bounded at 2% and 18%; the fixed market is 9.9%. The protocol fee is 20% of borrower interest. Full detail in [LIQUIDITY-PROVIDERS.md](LIQUIDITY-PROVIDERS.md#3-markets).

### 4.4 Chains: Base is home, not a boundary

- Base is the home chain today. The contracts are EVM-standard and portable.
- USDC moves natively across chains through Circle's **CCTP** (burn and mint, no wrapped USDC), and bridge aggregators route other assets. A partner's users and an LP's capital can sit on whichever chain they already use; dollars reach the credit markets quickly and cheaply.
- The collateral never moves. BTC stays on Bitcoin wherever the dollars are.

### 4.5 Liquidation router

- Anyone can call the health check. A liquidatable loan locks withdrawals, the protocol specifies the lot, and the TSN validates and signs the sweep.
- A router then picks the track:
  1. **Zero-confirmation partner settlement** (in development): a dedicated partner with deep BTC/USD flow settles USDC immediately, without waiting for Bitcoin confirmations, minimising lenders' exposure to further price moves.
  2. **Dutch auction** (live, the fallback): permissionless, declining price, first bidder wins. USDC settles in seconds; BTC is delivered on the next block. The auction SDK and server are public; there is no privileged liquidator set.
- Simple today, adaptive as volume grows. Detail in [PROTOCOL-RISK-FRAMEWORK.md §8](PROTOCOL-RISK-FRAMEWORK.md#8-liquidation).

### 4.6 Liquidity

- Lenders supply USDC to the credit markets and earn the interest borrowers pay. No token emissions.
- The **Earn SDK** lets any app offer that yield to its own users. Live today with HeyElsa.
- Detail in [LIQUIDITY-PROVIDERS.md](LIQUIDITY-PROVIDERS.md).

## 5. Who integrates, and how

**Integrators:** wallets, neobanks, custodians and mining-infrastructure platforms whose users hold BTC and need dollars. **Borrowers** are anyone with a bitcoin balance sheet: wealth in BTC, obligations in dollars. A holder paying a tax bill, a founder making payroll and a miner paying a power invoice are the same customer at different sizes. The vault does not ask which one you are.

**Agents** are a focus segment. Software that holds BTC and needs dollars cannot open a bank account; it can open a credit line against a vault.

| Mode | You build | Surge provides |
|---|---|---|
| **Borrow SDK** | Your borrower UX and your user relationship | Vault creation, signing, credit markets, liquidity, liquidation, servicing events |
| **Earn SDK** | A yield surface for your users' USDC | Market access, share accounting, live rates |
| **TSN operator** | Run a signer node to the network's security standard | Signer software under licence; fee share accrues on-chain and you withdraw it yourself |
| **Liquidation bidder** | A bidding strategy | Public auction SDK and server |

### What the integrator does not have to do

- Hold the user's bitcoin
- Fund loans from its own balance sheet
- Write or audit Bitcoin script
- Run a liquidation desk
- Source dollar liquidity

What it still owns: its user relationship, its own onboarding, and whatever obligations its own business model carries. See [REGULATION.md](REGULATION.md) §6.

### Economics

- Integrators set their own borrower-facing fee on top of the protocol rate and keep it. Contact us for current commercial terms.
- The protocol retains 20% of borrower interest. It funds the signer network, audits, security and integrations; lenders receive the other 80%.
- Specific TSN members, those running signer nodes as a commercial service, receive a share of protocol fees, accrued on-chain and withdrawn by each member. Other seats are run by organisations with a direct interest in the protocol, such as large distribution partners, without a fee share.

## 6. Status

| Component | Status |
|---|---|
| Taproot vaults, repayment and exit paths | Live on Bitcoin mainnet since April 2026 |
| Variable and fixed credit markets | Live on Base |
| Dutch auction liquidation (router fallback) | Live |
| Cross-chain USDC via CCTP | Live |
| Earn SDK | Live with partner integrations |
| Borrow SDK | Documented, first integrations under way |
| Surge Borrow (iOS, Android) and Surge Earn | Live, first-party apps on the same rails |
| Public dashboards and signer monitor | Live |
| Security audits, Bitcoin side and EVM side | Phase 1 published at [surge.credit/security](https://surge.credit/security) |
| Founding members of the Threshold Signer Network | Announcement upcoming |
| New partner integrations | Announcements upcoming |
| Multi-source price feeds cross-checked by signers | In build |
| Multisig credit with hardware wallet support (e.g. Ledger, BitBox) and web interface | In build |
| Zero-confirmation liquidation partner track | In development, release upcoming |
| Insured Taproot vaults | Roadmap |

## 7. Honest limits

- The cryptographic stack (threshold Schnorr for Bitcoin vault spends) is novel and has no peer deployments at this scale. Audits reduce risk; they do not remove it.
- The liquidation spend path is satisfied by a TSN threshold signature without the borrower. Fairness on that path is enforced by the signers' policy checks, not by Bitcoin script, because Bitcoin script cannot read a price. This is the most scrutinised part of the design and the reason the signer set must be independent.
- The exit path opens after the term, not before. It guarantees eventual recovery; it does not let a borrower leave early or avoid a valid liquidation.
- Auction depth at large scale is demonstrated by stress tests, not yet by production volume.

## 8. Verify

| What | Where |
|---|---|
| Vaults, markets, loans, auctions | [markets.surge.credit](https://markets.surge.credit) |
| Signer health, uptime, heartbeat | [signer.surge.foundation](https://signer.surge.foundation) |
| Docs, including both SDKs | [docs.surge.credit](https://docs.surge.credit) |
| Audit reports | [surge.credit/security](https://surge.credit/security) |
| Source | [github.com/surgecredit](https://github.com/surgecredit) |
| Contract addresses | [LIQUIDITY-PROVIDERS.md §9](LIQUIDITY-PROVIDERS.md#9-verify-everything) |

_Last reviewed: November 2026. Not an offer of securities; not legal, tax or investment advice._
