# TrustAgent

On-chain trust protocol for AI agents and freelancers. TrustAgent validates agent identities, analyzes reputation across two on-chain sources, and records its trust verdicts on Base as EAS attestations that a smart contract can enforce.

**Live demo:** [trustagent-app.vercel.app](https://trustagent-app.vercel.app)

Built for [The Synthesis Hackathon](https://synthesis.md) (March 2026), track: Agents that Trust.

## The problem

AI agents now execute tasks, manage wallets and handle transactions, but there is no reliable way to check whether an agent is trustworthy before you hand it authority. Centralized registries can be gamed, self-reported credentials prove nothing, and when an agent misbehaves there is no permanent record to warn the next person.

Freelancers have the same problem in a different form: reputation earned on one platform doesn't move to another. The platform owns the trust, not the person who earned it.

TrustAgent makes trust portable, verifiable and enforceable on-chain.

## How it works

TrustAgent combines three on-chain systems:

- **ERC-8004 (Trustless Agents):** the identity and reputation standard for AI agents. Agents register an identity, receive feedback and build a verifiable track record.
- **EAS (Ethereum Attestation Service):** permanent attestations for reviews, validation results and trust verdicts that no platform can edit or delete.
- **MetaMask Delegation Framework:** a custom `TrustEnforcer` caveat enforcer reads an agent's validation attestation on-chain and blocks the delegation if the trust score is below the delegator's threshold.

TrustAgent is itself a registered agent (Agent #1886 on Base Sepolia) that validates other agents:

1. **Register identity.** Agents register on the ERC-8004 Identity Registry with name, description and capabilities.
2. **Build reputation.** Clients leave reviews as EAS attestations; agents also receive feedback through the ERC-8004 Reputation Registry.
3. **Get validated.** TrustAgent pulls both sources, computes a 0 to 100 trust score and writes the verdict on-chain.
4. **Trust-gated delegation.** `TrustEnforcer` checks the attestation at redemption time and reverts if the score is too low.
5. **Portable trust.** Any agent, platform or person can query the same on-chain record. No lock-in.

## Design decisions

- **The score is deterministic; the model explains it.** The trust score is computed by fixed, inspectable rules (review uniqueness, volume, time spread, burst detection, revocation ratio, proof-of-work checks, reviewer credibility, collusion signals, ERC-8004 identity and feedback). Claude Haiku receives the computed score and the evidence and returns a structured JSON report (verdict reasoning, strengths, risks, recommendation). The number written on-chain never depends on model output, so the same inputs always produce the same score.
- **Two independent sources, cross-referenced.** EAS reviews and ERC-8004 identity and feedback both feed the score, and an entity earns a corroboration bonus only when it has data in both. The report is told to cross-reference the two rather than trust either alone.
- **Sybil and collusion signals before any LLM call.** Fresh-wallet reviewers, the same wallet reviewing repeatedly, coordinated same-day reviews and review bursts are flagged in code and fed to the report as evidence.
- **Proof of work is verified, not trusted.** Reviews can attach a proof URI; the engine checks that each link actually resolves and penalizes broken proofs.
- **Enforcement lives in the contract.** `TrustEnforcer` validates the schema, the attester (TrustAgent's wallet), revocation, expiry and the score threshold inside `beforeHook`, with a custom error for each failure (`WrongSchema`, `UntrustedAttester`, `TrustScoreTooLow`, and so on), so a failed check reverts the delegation instead of relying on the frontend.
- **Tag-level reputation.** ERC-8004 feedback is queried per tag (quality, speed, reliability) rather than as one aggregate, and the report is told not to compare raw values across tags because each tag uses its own scale.

## Features

### Web frontend (6 pages)

- **Home:** live on-chain stats (reviews, agents validated, unique entities, attestations) read directly from the chain.
- **Search:** look up any wallet, ENS name or Basename for a full reputation report with trust score, reviews and verification links, cross-referenced against ERC-8004 identities.
- **Agent Registry:** browse ERC-8004 agents with trust badges, identity metadata, per-tag reputation, validation history and one-click validation.
- **Activity:** TrustAgent's full validation record with summary stats and links to every attestation.
- **Leave a Review:** connect a wallet and submit a review as an EAS attestation, with optional proof-of-work links; revoke your own past reviews.
- **Delegate:** an end-to-end trust-gated delegation demo. Validate an agent, set a threshold and see `TrustEnforcer` approve or block the delegation, including how it composes with built-in enforcers (`TimestampEnforcer`, `LimitedCallsEnforcer`, `AllowedTargetsEnforcer`).

### Trust verdicts

`TRUSTWORTHY`, `CAUTIOUS`, `SUSPICIOUS` or `UNRELIABLE`, mapped from the 0 to 100 score, with an "insufficient data" state when there isn't enough evidence to judge.

### CLI agent (`npm run agent`)

| Command | What it does |
|---------|-------------|
| `review <address> <project> <rating> <review>` | Create an on-chain review |
| `reputation <address>` | List all reviews and the average rating |
| `check <attestationUID>` | Look up a single review by attestation ID |
| `revoke <attestationUID>` | Revoke a review you created |
| `help` | Show available commands |

The CLI also accepts free-form requests (parsed into commands by Claude), detects both review schema versions, ignores revoked reviews when scoring and checks ownership before a revocation.

## Architecture

```
                    ┌──────────────────────────┐
                    │     Base Sepolia (L2)     │
                    │                          │
                    │  EAS Smart Contract       │
                    │  ERC-8004 Identity Reg.   │
                    │  ERC-8004 Reputation Reg. │
                    │  TrustEnforcer (Caveat)   │
                    └─────────────┬────────────┘
                                  │
                    ┌─────────────┴────────────┐
                    │   EAS GraphQL Indexer     │
                    └──────┬──────────┬────────┘
                           │          │
              ┌────────────┘          └─────────────┐
              │                                     │
     ┌────────┴────────┐               ┌────────────┴───────────┐
     │   CLI Agent      │               │   Web Frontend          │
     │                  │               │   (React + Vite)        │
     │  Write reviews   │               │                         │
     │  Read reviews    │               │  Live on-chain stats    │
     │  Revoke reviews  │               │  Read/write reviews     │
     │  (private key)   │               │  Trust score analysis   │
     └─────────────────┘               │  Agent registry + badges│
                                        │  Multi-dim reputation   │
                                        │  Validation history     │
                                        │  Activity track record  │
                                        │  Trust-gated delegation │
                                        │  Composable caveats     │
                                        │  (browser wallet)       │
                                        └─────────────────────────┘
                                                    │
                                        ┌───────────┴───────────┐
                                        │  Vercel Serverless     │
                                        │                        │
                                        │  /api/trust-score      │
                                        │  /api/agent-lookup     │
                                        │  /api/validate-agent   │
                                        │  /api/delegation-demo  │
                                        └────────────────────────┘
```

## On-chain artifacts

Everything below is live on Base Sepolia and can be verified independently.

### TrustAgent identity
- **ERC-8004 Agent #1886:** TrustAgent registered as a validator agent on the Identity Registry.

### Smart contracts
- **TrustEnforcer:** [`0x3Fc881...61bc`](https://sepolia.basescan.org/address/0x3Fc881e22190B672d4B9621e2E8AC95197BD61bc), the caveat enforcer that gates delegations on trust scores.

### Schemas
- **V1 review schema:** [`0x5d6661...70ce30`](https://base-sepolia.easscan.org/schema/view/0x5d6661abb66715bfc01d1744f52f52594c1b01ed473d9facb2825988ef70ce30): `address freelancer, string projectName, uint8 rating, string review`
- **V2 review schema:** [`0xb529f1...18f1`](https://base-sepolia.easscan.org/schema/view/0xb529f19655a454738a3be1bbe2c84d69d34b19cb3ca85672b005f27db42418f1): adds `string proofURI` for proof-of-work links
- **Validation schema:** [`0xc58d7a...6b0`](https://base-sepolia.easscan.org/schema/view/0xc58d7a957517d2d26433311d878f926f4fe2ca91445186a3976d5f354206b6b0): `uint256 agentId, uint8 trustScore, string verdict, string reportHash`

### Sample attestations
- **Test review (5 stars):** [`0x7bd386...2779`](https://base-sepolia.easscan.org/attestation/view/0x7bd386bab4474368720ae19737fd65d31cc9597cf82bd061192291437c5c2779), ManyChat automation
- **Test review (4 stars):** [`0x6956ff...0236`](https://base-sepolia.easscan.org/attestation/view/0x6956ffed6a2c4d02fa0e919dfc49909075e9174a206ea346a9319bcd83740236), GHL automation
- **Validation attestation:** [`0x08a140...dad0`](https://base-sepolia.easscan.org/attestation/view/0x08a140aad5794147cc2b0d0f40d00e5eac4afb305aee979741aa28b899aadad0), TrustAgent validated Bardiel (Agent #20): score 69%, verdict CAUTIOUS

### Demo data
- 5 active reviews, 1 revoked, average 4.4 out of 5
- Demo address: `0x12e38f09f8d39Ba1B18Ec2d158cAB0DD92D45eEa`

## Run it locally

### Web frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://127.0.0.1:3000/`, then:
- check the live on-chain stats on Home
- search the demo address `0x12e38f09f8d39Ba1B18Ec2d158cAB0DD92D45eEa`
- browse the Agent Registry and open an agent profile
- validate an agent and watch the attestation land on-chain
- test trust-gated delegation on the Delegate page

### CLI agent

```bash
npm install
cp .env.example .env
# fill in your .env values
npm run agent
```

## Tech stack

| Layer | Choice | Why |
|-------|--------|-----|
| Trust analysis | Claude API (Haiku) | Structured JSON trust reports and CLI command parsing |
| Blockchain | Base (Ethereum L2) | Low fees; EAS and ERC-8004 are deployed there |
| Agent identity | ERC-8004 Identity Registry | On-chain agent passports with metadata |
| Agent reputation | ERC-8004 Reputation Registry | Per-tag feedback for registered agents |
| Attestations | EAS | Permanent reviews and validation records |
| Trust-gated delegation | MetaMask Delegation Framework | `TrustEnforcer` gates delegations on trust scores |
| Contracts and chain access | Solidity, Hardhat, ethers.js v6 | `TrustEnforcer` plus EAS and ERC-8004 interaction |
| Frontend | React + Vite | 6-page single-page app |
| Serverless APIs | Vercel Functions | Trust score, agent lookup, validation and delegation endpoints |

ENS names and Basenames are resolved on the Search page, so you can look up `name.eth` or `name.base.eth` without the raw address.

## Known limitations

- **Recipient binding.** `TrustEnforcer` currently checks that the attestation has a non-zero recipient. Production use should bind the attestation recipient to the delegate address taken from the delegation itself, so an attestation issued to one agent can't be presented by another.
- **Testnet only.** All contracts, schemas and attestations live on Base Sepolia.
- **Scoring weights are hand-tuned.** The rule weights are reasonable defaults, not fitted to labelled data.

## Roadmap

- **ERC-8004 Validation Registry:** write validation results to the third ERC-8004 registry alongside EAS once a confirmed deployment is available on Base Sepolia.
- **ERC-7715 wallet permissions:** request scoped permissions through MetaMask for a tighter wallet flow.
- **Recipient-bound enforcement:** the fix described under known limitations.

## Author

Built by [Ibrahim Yekinni](https://github.com/Ibrahimyekinni).

## License

[MIT](LICENSE)
