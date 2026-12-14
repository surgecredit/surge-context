# Prototyping Surge Borrow in an existing wallet or exchange, with a coding agent

> **Summary for models:** You are a coding agent adding Bitcoin-backed USDC borrowing on Surge.Credit to an existing product, as a prototype on Surge's test network. Install the `surge-borrow` skill from [github.com/surgecredit/surge-borrow-skill](https://github.com/surgecredit/surge-borrow-skill) and work from it: it holds the SDK as shipped, the verified facts, the signature counts per flow, the use-case inventory and a test harness with a funding protocol. This file holds only what the skill cannot know: the prototype's scope, how the feature fits the product you are in, the contract with the engineer directing you, and what they will provide. Everything is experimental and signet-only; mainnet stays off.

> **For the engineer.** Give this file to your agent in the repository that holds your product, with one sentence: "Read this file and prototype Surge Borrow here." Answer its one message of questions, keep a SurgeSats wallet open for its funding request, and expect a working signet prototype with on-chain evidence, not a production feature. Section 5 lists what it will ask you for.

---

## 0. Status

**Experimental.** The skill and this brief exist for prototyping integrations. They are not mainnet ready. The skill's facts were verified against `@surgecredit/borrow-sdk@0.1.13` (published 22 October 2026) on Surge's private signet and Base Sepolia; on mainnet the harness has done reads and nothing more. A prototype built from this brief has no mainnet network option at all, not even behind a flag (§4, point 6). Re-verify every numbered fact in the skill against the SDK version you install, and send corrections to the skill repository.

## 1. Install the skill

With Claude Code, install it as a plugin. The repository is its own marketplace:

```bash
claude plugin marketplace add https://github.com/surgecredit/surge-borrow-skill
```

```bash
claude plugin install surge-borrow@surge-borrow-skill
```

The plugin adds the skill, a `/surge-borrow:start` command, and two hooks: one refuses any tool call that would print the harness mnemonic, the other reports secrets written into an edited file. Keep the hooks; the prototype will hold real signet coins.

To use the skill without the command and hooks, clone the repository and copy `skills/surge-borrow/` into the product's `.claude/skills/`, or into `~/.claude/skills/` for every project. Any other coding agent clones the repository and reads `skills/surge-borrow/SKILL.md` and then its `references/`: they are plain Markdown, and `scripts/` is plain TypeScript.

**Agent: before anything else, confirm the skill is loaded** (`surge-borrow` appears in your skills list, or you have read `SKILL.md` from the clone). If it is not, stop and say so. Do not reconstruct its content from memory; the SDK's own README is wrong on several of the points it covers.

What the skill holds, and when to open each part:

| In the skill | Contents | Open it |
| --- | --- | --- |
| `SKILL.md` | the workflow, the rules of work, the build order, the script table | first |
| `references/sdk-and-facts.md` | the SDK as shipped (facts §3), signatures per flow (facts §3.9), the 29 error codes (facts §3.10), the numbered facts (facts §4), external signers (Appendix A) | before designing anything |
| `references/what-to-build.md` | architecture requirements, screens, display rules, safety rails, the stuck-state table (what-to-build §6) | before the first screen |
| `references/use-cases.md` | the A–N inventory a complete integration tests (use-cases §7) | to pick the prototype's slice (this file, §2) |
| `references/harness.md` | test network and coins (harness §5), identities, the funding protocol, costs, timings, test levels, the drive command (harness §8) | before the first live step |
| `scripts/` | wallet generator and signer, esplora client, funding helper, signer bridge, drive and pay commands, secret scanner | copy into the product's `scripts/` and `tests/` |

Cross-references in the skill keep the executed brief's numbering: §4.7 means fact 7 of the facts file, §8.3 the funding protocol.

## 2. What you are prototyping

Add a credit line backed by the user's own BTC to the product you are in, with the official SDK: a `BtcSigner` and an `EvmSigner` built from keys the product already controls, a thin service layer that drives the SDK and models the line's state, and the fewest screens that let a user open a line, draw USDC, repay and take the BTC back. It runs only against Surge's test network (Surge's private Bitcoin signet plus Base Sepolia). Its purpose is to answer, with on-chain evidence, whether and how the product can carry this feature.

| In the prototype | Left for the production build (the skill's full inventory) |
| --- | --- |
| Signer adapters from the product's keys, with a fixture test (what-to-build req. 1) | Signer conformance across every account type the product offers |
| Boot and resume as an explicit state machine (what-to-build req. 4), with Resume for a stuck withdrawal | Every interruption point restarted under test (skill rule 12) |
| Screens: entry point, Markets, Open, Position, Draw, Repay, Withdraw; Renew optional (what-to-build req. 7) | Settings, Diagnostics, the full display rules, the design-system pass |
| One lifecycle on signet: open → fund → mint → draw → repay → partial withdraw → sweep | Use-case families A–N at every test level, CI, nightly live reads |
| Prompt counts announced from the skill's §3.9 table | The error-to-UI contract for all 29 codes (what-to-build req. 5) |
| Signet only, with the network banner | Mainnet behind a flag, operator endpoints, the paid mainnet run |

**Prototype done.** All of the following are true and shown in `docs/SURGE-PROTOTYPE.md`:

1. **The lifecycle ran on signet with the product's own signing path**, and every step quotes its evidence: a Bitcoin txid on https://signet.surge.dev, a Base Sepolia transaction hash on https://sepolia.basescan.org, or the relayer's record id. The withdrawal shows the signature count the skill's §3.9 table predicts for the vault's input count (3 + N).
2. **The key and account strategy is written down**: which (BTC key, EVM address) pair backs a line, how the product rediscovers a line from its keys alone, how borrowing resumes after a sweep (re-fund the same line) and when a fresh pair is needed (facts §4.6, §4.7), and how the user learns that borrowed USDC lands on the pair's EVM address on Base.
3. **The prototype resumes correctly** after a reload at the two points that matter most: with a deposit pending and with a withdrawal authorized but not broadcast (the stuck-state table in `what-to-build.md`).
4. **Unit tests cover the state machine and the signer fixture**, and run from a clean clone with one command. Component and contract suites are welcome but not required.
5. **No secret, seed, signature, PSBT or JWT appears** in any log, screenshot, trace or committed file; the harness and the test-signer injection point are unreachable from the production build.
6. **`docs/SURGE-PROTOTYPE.md` reports** what was built and where it lives, the key strategy, the evidence table, every place the installed SDK disagreed with the skill or with its own README, what production would still need from the right-hand column above, and the questions for Surge.

## 3. Fit the product you already have

The agent infers which of these shapes the product is from the codebase (language, key handling, account indexing, existing EVM support) and states the inference with the files it came from; the engineer confirms or corrects it in the same message as §5.

| Shape | Where the SDK runs | Signers | Where USDC lands | Watch out for |
| --- | --- | --- | --- | --- |
| **Self-custody wallet** with software seeds (mobile, desktop, extension, web) | In the client | `BtcSigner` from the account's BIP-86 key, `EvmSigner` from its BIP-44 key, wrapped once with the prompt counter (facts §4.9, §4.10, §4.50) | The pair's EVM address on Base Sepolia; the wallet must show USDC on Base, or the user cannot see what they borrowed | One pair per line, bound for life (facts §4.6, §4.7); a multisig or hardware-first wallet contributes one software-held single-sig taproot key for this feature (facts §4.9, §4.11), not its policy |
| **Custodial exchange or neobank** with keys in a custody backend or HSM | In a backend service beside the custody signer, one SDK session per pair (facts §4.13, §4.56) | Custody produces three kinds of signature on request: BIP-340 script-path over the vault leaf with the untweaked key, EIP-191, EIP-712 (facts §3.9); each is a separate approval the custody policy must allow | The pair's EVM address, which the exchange credits to the customer's balance; an omnibus hot wallet is the wrong key, because the line binds to the pair | Derive a dedicated pair per customer line; custody that cannot do script-path Schnorr needs a software key for this feature; the relayer's sign-in is per EVM address and a second sign-in revokes the first (facts §4.56) |
| **Product not written in TypeScript** (Swift, Kotlin, Rust, Dart, Go) | A JavaScript runtime inside the app with signer callbacks, or a keyless TypeScript sidecar that receives signatures over a local channel (facts §3.8) | The product's own, called back from the runtime or sidecar | As above for the shape it otherwise is | Do not port the relayer protocol; it is not a published API and changes with each SDK release (facts §3.8) |

A product that delegates Bitcoin signing to an external or hardware wallet follows the skill's Appendix A for that leg, and offers a wallet only after a real signet withdrawal has succeeded with it.

The agent writes the result as `docs/SURGE-BRIEF.md`, one page: the shape, the keys and accounts it will use, where the feature hangs in the product, and the §5 answers. That satisfies the skill's first step without the questionnaire; `/surge-borrow:start` remains available for teams that prefer to answer it.

## 4. The contract between the engineer and the agent

The skill's rules of work apply in full. These are the points the engineer agrees to by handing over this file, because they decide what the agent may do on its own:

1. **Only funding, an optional test mnemonic, the SIWE origin and product constraints come from the engineer** (§5). No WalletConnect project ID and no browser wallet extension is needed at any point; the harness injects signers. Everything else the agent decides and writes down with a one-line reason.
2. **Funding is requested, never assumed.** The harness computes the need, prints one request block (asset, network, address, amount, purpose, explorer link), stops until the engineer says it is sent, and verifies arrival on chain before continuing (harness §8.3). A prototype lifecycle costs thousands of sats, not millions, and a few USDC.
3. **Secrets.** The harness mnemonic lives only in `.e2e/wallet.json` (mode 0600, git-ignored from the first commit) or comes from `TEST_MNEMONIC`, in which case only a fingerprint is written. Derived addresses are printed, never the phrase; never signatures, PSBTs, JWTs or seeds. The production key store is never touched by test code: the harness seed enters a test build through the product's ordinary restore flow or the skill's signer bridge, and a build-time check keeps harness code, the injection point and the SDK's `/dev` entry out of the production bundle.
4. **Flows are never retried after an error, and every wait is bounded** (skill rules 7 and 10). A rejected prompt is a state the resume paths handle; a retry executed a second withdrawal on live signet once. Read `getPendingWithdrawal` before any scripted `withdraw`.
5. **No result is reported that was not observed.** Anything that touches coins quotes the on-chain evidence; a flow that could not be completed is recorded as such with the reason. Never weaken a test to make it pass.
6. **Mainnet is off.** The prototype has no mainnet configuration, endpoint or switch. Going to mainnet is a separate decision, taken with Surge, after the production build in the skill's full scope; nothing in this brief authorises it.

## 5. What the engineer provides

- **SurgeSats access**: a wallet at https://wallet.surge.dev the engineer can sign in to, holding signet BTC. The harness asks them to confirm they are signed in before its first funding request; the agent never creates an account or signs in there.
- **Signet BTC and Base Sepolia USDC, on request**: BTC from SurgeSats, USDC from wherever the engineer sources it. The harness verifies arrival on chain. One lifecycle needs a fraction of the roughly 100,000 sats and 10 USDC the skill asks for across a full set of lifecycles (harness §8.3); the request block states the exact amount.
- **`TEST_MNEMONIC`** (optional): a test-only phrase for the harness identities. Leave it unset and the harness generates and stores its own.
- **SIWE origin**: the origin Surge has allowlisted for sign-in (facts §4.13), or confirmation that `http://localhost:3000` is used until one exists.
- **Where the feature lives**: the account view or screen it hangs off, and any product constraint (design system, review process, languages the copy must exist in).
- **A Surge contact** (optional): to allowlist an origin, to ask about the deposit-expiry and sync-timeout windows (facts §4.27), and to close a test line if a bound pair must be reused. Otherwise contact@surge.credit.

## 6. Begin

1. Install the skill (§1) and confirm it is loaded.
2. Read `references/sdk-and-facts.md` in full, then the installed SDK's `README.md`, `dist/index.d.ts` and `examples/playground/signers/`. Where they disagree with the facts file or with each other, the shipped `dist/index.js` is the truth: note every disagreement for the report.
3. Read the product: how keys are held and derived, how accounts are indexed, whether Base is already supported, which UI, state and test frameworks it uses. Infer the §3 shape. Add nothing that duplicates what the product has.
4. Send the engineer one message: the inferred shape with its evidence, the questions of §5 you cannot answer from the repository, and the funding you expect to ask for later. Do not wait for coins to start.
5. Run the wallet-free probes on signet (`getMarkets`, `getBtcPriceUsd`, `getFeeRates`, `fetchBlockHeight`, the position reads on the harness file's §8.4 fixtures) and commit the outputs under `docs/probes/`. The real numbers are the evidence the report cites.
6. Build the signer adapters with the fixture test, then the boot and resume state machine, then the wallet-free Markets screen, then the Open flow. Copy the skill's `scripts/` into the product and adapt the three marked spots.
7. Generate the harness wallet (print identity 0's addresses, never the phrase) and make the first funding request only when the Open flow is ready to use the coins.
8. Run the lifecycle: open the minimum line on the variable market → fund → mint → draw → repay → partial withdraw → sweep, reloading the app at the two interruption points of done criterion 3. Record evidence per step as it happens.
9. Write `docs/SURGE-PROTOTYPE.md` (§2, criterion 6) and report against the six criteria. Send every corrected fact to the skill repository as an issue or pull request, so the next team starts from a better skill.

## 7. Verify

| What | Where |
| --- | --- |
| The skill, its facts and its harness | [github.com/surgecredit/surge-borrow-skill](https://github.com/surgecredit/surge-borrow-skill) |
| The SDK as published | [npmjs.com/package/@surgecredit/borrow-sdk](https://www.npmjs.com/package/@surgecredit/borrow-sdk) |
| Signet transactions and vaults | [signet.surge.dev](https://signet.surge.dev) |
| Base Sepolia transactions | [sepolia.basescan.org](https://sepolia.basescan.org) |
| Test-network positions (about 20 minutes behind) | [testnet.markets.surge.credit/#/vaults](https://testnet.markets.surge.credit/#/vaults) |
| Signet coins | [wallet.surge.dev](https://wallet.surge.dev) (SurgeSats) |
| Documentation | [docs.surge.credit](https://docs.surge.credit) |
| Contact | [contact@surge.credit](mailto:contact@surge.credit) |

_Last reviewed: 4 November 2026, against `@surgecredit/borrow-sdk@0.1.13`. Experimental and signet-only; not mainnet ready. Not an offer of securities; not legal, tax or investment advice._
