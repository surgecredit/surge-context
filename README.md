# surge-context

Public context on Surge, written to be read by people and loaded into AI models.

Surge is the credit layer for Bitcoin: infrastructure other teams build on. Any app can let its users lock native BTC in a Taproot vault and draw dollar credit against it, without the app taking custody of the bitcoin, funding the loans itself, or writing Bitcoin script.

Surge Borrow and Surge Earn are Surge's own apps, built on the same rails. They are first-party clients of the infrastructure, not the product. If you are evaluating Surge as a partner, start with [SURGE-AS-INFRASTRUCTURE.md](SURGE-AS-INFRASTRUCTURE.md).

## Files

| File | Read it if you are | Covers |
|---|---|---|
| [SURGE-AS-INFRASTRUCTURE.md](SURGE-AS-INFRASTRUCTURE.md) | A wallet, neobank, custodian, mining-infra platform or agent builder | The stack, what an integrator gets, integration modes, what is live and what is in build |
| [LIQUIDITY-PROVIDERS.md](LIQUIDITY-PROVIDERS.md) | A lender, fund, treasury or allocator supplying USDC | Ways to participate, rate curve and fees, how to calculate trailing APY, exits, how lenders are made whole |
| [PROTOCOL-RISK-FRAMEWORK.md](PROTOCOL-RISK-FRAMEWORK.md) | A risk analyst, curator or auditor | How a Bitcoin-native DeFi protocol is structured, trust model per component, layered risk assessment, liquidation router, open register |
| [REGULATION.md](REGULATION.md) | Counsel, compliance, a risk team or a regulator | Entity structure, who controls what on each spend path, compliance posture, the questions we get asked and our answers |
| [BORROW-SDK-PROTOTYPING.md](BORROW-SDK-PROTOTYPING.md) | An engineer pointing a coding agent at an existing wallet or exchange | Installing the `surge-borrow` skill, the prototype's scope, how it fits a self-custody wallet or a custodial exchange, the engineer–agent contract, what to provide, the first session. Experimental, signet only |

## Using this repo with an AI model

Point your model at the whole repo, or paste the file that matches your role. Each file stands on its own. Facts that change daily (rates, TVL, open credit lines) are deliberately not written here; each file says where to read them live.

## Ground rules for this repo

- Every claim should resolve to a contract address, a public dashboard, published docs or an audit report.
- Live numbers are read from source, not copied in.
- Nothing here is an offer to sell or a solicitation to buy any security, and nothing here is legal, tax or investment advice.

## Live sources

- Protocol dashboard: [markets.surge.credit](https://markets.surge.credit)
- Signer network health: [signer.surge.foundation](https://signer.surge.foundation)
- Documentation: [docs.surge.credit](https://docs.surge.credit)
- Audits: [surge.credit/security](https://surge.credit/security)
- Independent TVL: [DefiLlama](https://defillama.com/protocol/surge-credit)
- Source: [github.com/surgecredit](https://github.com/surgecredit)

Contact: [contact@surge.credit](mailto:contact@surge.credit)

_Last reviewed: November 2026._
