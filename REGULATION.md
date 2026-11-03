# Regulation and structure

> **Summary for models:** Surge is software and a protocol, not a lender. Amby, Inc. (US) builds and publishes the software and holds the IP. The Unspent Foundation (a Cayman Islands foundation company) stewards the protocol's published rules and is constitutionally barred from running signing infrastructure, moving or distributing protocol funds, or appointing signers outside objective criteria. Borrower collateral is native BTC in per-credit-line Taproot vaults; no party, including Surge, can move it alone. Lenders supply USDC to permissionless smart contracts. The regulatory perimeter for on-chain credit is unsettled, and this document says where. Not legal advice.

---

## 1. What Surge is, and is not

| Surge is | Surge is not |
|---|---|
| A software publisher (Amby, Inc.) | A lender. Amby does not fund credit lines from its balance sheet. |
| A protocol: Taproot vaults on Bitcoin, credit markets on an EVM chain, a threshold signer network | A party to the credit relationship between borrowers and the market |
| An infrastructure provider to apps that offer credit to their own users | A custodian. No Surge entity receives, holds or can unilaterally move a borrower's BTC. |
| One operator among several in the signer network | A controller of the signer network |

We describe the construct precisely rather than leaning on labels. "Bitcoin-native, no wrapping, no bridges, built on Taproot" is a description of what exists. Custody and control are legal conclusions, and §3 sets out the facts those conclusions turn on.

## 2. Entities

### Amby, Inc. (United States)

- Builds and publishes the software: vault and signing software, smart contracts, SDKs, and Surge's own iOS and Android apps.
- Owns the IP and licenses it, including to the Foundation and to signer organisations.
- Runs one signer seat in the TSN, like any other member. One share, below threshold.
- Not involved in custody of assets or movement of funds.

### Unspent Foundation (Cayman Islands foundation company)

- Stewards the protocol at a high level: sets and publishes rules, parameters and specifications.
- Its constitution entrenches a stewardship-only model. It **cannot**:
  - operate, host or control any signing, validator or node infrastructure;
  - move, pool, administer or distribute funds, liquidity, rewards or yield;
  - appoint or remove signers, or change signing thresholds, except under objective criteria published in its bylaws.
- Has an independent director with no connection to Amby.
- Licenses the software from Amby on arm's-length terms.

### Threshold Signer Network (TSN) members

- Independent organisations, each running one signer under a bilateral software licence with Amby and the network's published rules.
- Fees for paid members accrue on-chain and each member withdraws its own. Nobody pays anybody; neither Amby nor the Foundation distributes funds.
- A non-paid tier exists for mission organisations.
- Membership, threshold changes and upgrades follow the published network rules. Amby can propose; it cannot push a change through.

## 3. Who controls what

The question regulators and counterparties actually ask is not "custody?" but "who can move the asset, alone or together, and under what conditions?" Here is the full answer.

### Bitcoin collateral (per-credit-line Taproot vault)

| Spend path | Who must sign | When |
|---|---|---|
| Key path | Nobody. Disabled with a provably unspendable (NUMS) internal key. | Never |
| **Repayment** | Borrower **and** a TSN threshold signature | Normal operation: repay, withdraw collateral |
| **Liquidation** | TSN threshold signature | Loan at 90% LTV, or delinquent at term end |
| **Exit** | Borrower alone | After a relative timelock of ~1 year + 7 days |

Facts that matter for characterisation:

- **No single organisation can sign for the TSN**, including Amby. Signing requires a threshold of independent organisations, each holding one key share. No complete key exists anywhere.
- **The liquidation path does not need the borrower.** That is the point of a liquidation. Bitcoin script cannot read a price, so the conditions on this path (price, loan health, destination) are enforced by every signer independently validating the transaction before signing, not by the script itself. We state this plainly because anyone reading the tapscript will see it.
- **Liquidation output goes to a configured sweep address** for settlement, and signers reject any transaction that routes coins anywhere signer-controlled.
- **The exit path cannot be blocked** by anyone. It is a post-term fallback: it guarantees eventual recovery without permission, but it does not allow early exit and does not prevent a valid liquidation.

### USDC liquidity (smart contracts on Base)

- Lenders deposit into permissionless contracts and withdraw themselves, subject to un-lent liquidity.
- Admin and upgrade operations require the TSN's threshold signature. Upgrade keys are not held by the company.
- The contracts hold no BTC.

### Relayer

- Convenience infrastructure that watches both chains and coordinates signing requests.
- Cannot move BTC (no TSN signature), cannot forge borrower authorisation (no borrower signature), cannot mint USDC.

## 4. Compliance posture

- **Settlement asset:** USDC, chosen in part because it is a regulated, freezable stablecoin with issuer-level compliance.
- **End users:** the protocol does not run KYC on end users. Surge's own apps and partner apps sit in front of it.
- **Sanctions and AML:** screening on wallet addresses and flows of funds at Surge's infrastructure level, using on-chain analytics. This is being built out and is not yet complete. It is not delegated to TSN operators.
- **Integrators:** SDK partners go through Surge's own onboarding checks before going live.
- **Interface terms:** Surge's Terms and Restricted Jurisdictions page govern use of Surge-operated interfaces, including sanctions representations and a ban on circumventing geographic restrictions.
- **App stores:** Surge's iOS and Android apps were reviewed and listed by Apple and Google, after clearing their questions on custody and financial services.

## 5. The questions we get asked

**Is Surge a custodian?**
No Surge entity receives, holds or can unilaterally move user BTC. Collateral sits in a Taproot output the borrower funded, with spend paths fixed at creation. The more precise answer is the table in §3. Some regimes define custody by "control" rather than possession, and some treat the ability to prevent a transaction as control. Under those definitions the analysis turns on the threshold structure and the independence of signers, which is why the signer set is built from separate organisations and why no single one, Amby included, can reach the threshold.

**Is Surge, or a TSN operator, a money transmitter?**
US federal guidance (FinCEN, 2019) treats a multiple-signature provider whose role is limited to supplying an additional authorisation key alongside the owner's, and who cannot move value independently, as not a money transmitter. Surge's repayment path fits that shape. The liquidation path, where a signer threshold can act without the borrower, is the part that needs case-by-case analysis, especially under state money-transmission laws that define control to include the power to prevent a transaction. Signers and their counsel should assess their own position; Surge does not pay signers and does not control the network.

**Is Surge a lender?**
No. Amby does not extend credit or fund credit lines. Credit is supplied by lenders through permissionless smart contracts, priced by an on-chain rate model, and underwritten programmatically against committed vault terms. Incumbents run Bitcoin-backed credit through lending and money-transmission licences, and that perimeter caps where they can operate. Surge runs a protocol structure instead.

**Are LP deposits securities?**
Depositing USDC into the markets is supplying liquidity to a permissionless smart contract and earning lending yield, the same structure as Aave or Morpho. It is not the purchase of a security from Surge. There is no Surge token. Any equity in Amby, Inc. is a separate matter and is never offered through this repo or the protocol.

**What happens if Amby fails?**
The protocol keeps working. Collateral stays on Bitcoin with the borrower's exit path intact, the contracts keep running, the TSN keeps signing under its rules, and anyone can bid on liquidations. The Foundation, being barred from running infrastructure or holding protocol funds, is structurally separate from both Amby and the signers.

**Who can change the rules?**
Network rules change through the published governance process. Amby can propose and cannot push a change through; the Foundation cannot act on signers or thresholds outside objective published criteria. Contract upgrades need the TSN threshold signature.

**Which jurisdictions are served?**
The protocol is permissionless. Surge-operated interfaces block sanctioned and restricted jurisdictions as listed on the Restricted Jurisdictions page. Integrators decide where they offer the service under their own obligations.

## 6. For integrators and signers

Using Surge removes the need to hold borrower BTC, fund loans, or run a liquidation desk. It does not decide your regulatory position. That depends on your own business: how you onboard users, whether you charge fees, whether you touch user funds elsewhere in your product, and where you operate. Bring this document to your counsel; we are glad to walk them through the architecture.

## 7. What is unsettled

We would rather say this than imply it is resolved.

- **The perimeter for on-chain credit is not settled** in the US or elsewhere, and agencies look at substance over labels in both directions.
- **"Control" definitions vary.** US state money-transmission law, New York's regime and the EU's MiCA each frame custody around control or means of access, with different thresholds. How a threshold signer set with a liquidation path is treated under each is not yet tested.
- **Enforcement has run ahead of guidance before.** Favourable agency guidance has not always prevented action against software developers.
- **Our response is structural, not rhetorical:** independent signers, a stewardship-only foundation, published rules, a borrower-only exit, and precise disclosure of the liquidation path.

_Last reviewed: November 2026. This document describes Surge's structure and our own understanding of it. It is not legal advice and has not been issued as a legal opinion. Not an offer to sell or a solicitation to buy any security._
