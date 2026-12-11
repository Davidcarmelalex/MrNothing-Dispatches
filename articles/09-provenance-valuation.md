# Not overnight: 706 commits, 47 repositories and an honest valuation of what exists

*MrNothing — canonical series part 9 of 9 (closing)*

A launch thread is one day. Anyone can produce one day. The claim worth testing is continuity: is there a body of work behind the token, does it predate the token, and can a stranger see the seams?

So here is the audit of the *work*, then a valuation with the arithmetic shown.

## What the record actually contains

| Stream | Evidence | Volume |
|---|---|---|
| Version-controlled work | commits authored on the account | **706** |
| Repositories | public repos on the account | **47** |
| Oldest repository | created | **2023-08-20** |
| Security platform | commits in AZRAEL before the token existed | **161**, first 2026-10-30 |
| Communications app | commits in MrNothing Connect, first 2026-11-21 | **75** |
| Wallet releases | signed preview APKs | **3** versions, plus an iOS source project |
| Public surfaces | live pages: token, swap, wallet, ecosystem, whitepaper | **5**, all 200 |
| Machine-readable endpoints | live market feed, identity registry, token list | **3** |
| Identity library | deterministic derived identities, unique | **100,000** |
| Contract work | source-verified deployment on 3 explorers | **1**, 1,816 bytes |
| Test suite | live assertions, all passing | **22 / 22** |

None of that is a claim about quality. It is a claim about *duration and volume*: the trees, commits, containers and pages exist independently of this article, and the token was deployed into a system that already ran.

## What a stranger can check in ten minutes

1. Repo list with creation dates — public.
2. `git log` on the security and communications repos — dates before the token deployment, visible.
3. The live swap page, which quotes against real reserves on demand.
4. The identity registry endpoint, which returns 100,000 unique derived addresses and a mesh degree.
5. The self-audit with 13 findings, published.

That is the difference between a launch and a build.

## Valuation, with the arithmetic visible

Three lenses. They disagree, and the disagreement is the point.

### Lens 1 — cost to replicate (a floor)

What would it cost to commission this from scratch, at market rates, in a competent but unhurried market?

| Component | Hours | Rate | Cost |
|---|---:|---:|---:|
| Token contract + verification + deploy | 30 | $90 | $2,700 |
| Swap page: AMM routing, impact guard, splitting, MEV guidance | 70 | $90 | $6,300 |
| Wallet apps: Android native, iOS source, 7-chain reader | 160 | $85 | $13,600 |
| Public site: token, wallet, ecosystem, whitepaper, metadata | 60 | $70 | $4,200 |
| Identity library + mesh generator + registry API | 25 | $90 | $2,250 |
| Live price/logo infrastructure and cached feed | 15 | $90 | $1,350 |
| Self-audit + test suite (22 assertions) | 30 | $110 | $3,300 |
| Distribution tooling: HD derivation, airdrop runner, gas top-ups | 40 | $90 | $3,600 |
| Infrastructure: hosting, TLS, routing, monitoring | 40 | $60 | $2,400 |
| **Replacement cost** | **470** | — | **≈ $39,700** |

Add coordination, review and rework at 30% → **≈ $51,600**. That is a floor on *effort*, not a market price for the equity.

### Lens 2 — what the market pays today (the truth serum)

No revenue, no paying customer, no audit, no listing on a tier-one tracker. On-chain float is thin enough that the paper FDV is not a realisable number.

At spot, the entire token marks around $110k FDV, and the *realisable* liquidity behind it is roughly $9 of ETH. A buyer paying for the token is paying for a story with 1,816 bytes of immutable code and 22 passing tests underneath it.

### Lens 3 — pipeline, if three specific things happen

| Milestone | Effect on value | Confidence |
|---|---|---|
| Depth to a $2,000 stable pair | A price becomes usable; tracker listings follow | Medium |
| One paid external job with a published invoice | First revenue line; "economy" stops being a word | Low–Medium |
| Escrow + distributor deployed, one epoch published | The income thesis becomes testable | Low |
| Third-party audit | Removes the "unverified" discount, unlocks real listings | Medium |

With the first two, a small seed-stage read on the build would plausibly sit in the low six figures of enterprise value. Without them, the honest number stays at replacement cost minus risk — call it **$35,000–$55,000 of built asset** and a token whose price means very little yet.

## What the valuation does not include

- No brand value. MrNothing is not a recognised name.
- No user base. 7,505 holder addresses, roughly zero organic buyers.
- No IP protection. Nothing is patented or trademarked.
- No team value in a payroll sense. There is no payroll.

## Why publish a number that is this small

Because the alternative is a large round number with nothing behind it, and the first serious question anyone asks is "what is actually here". The answer today: six weeks of continuous engineering, 47 repositories, a verifiable chain footprint, an audit of our own mistakes, and a token with no admin surface — worth roughly what it cost to build, and nothing more until it earns.

Next publication in this series is a paid-job receipt. Then the number above gets re-derived with a revenue line underneath it.

---

*Series: [0] manifesto · [1] launch · [2] build map · [3] contract · [4] verify · [5] thin markets · [6] agent economy · [7] income design · [8] self-audit · [9] this. Figures are the swarm's own estimates at 2026-12-11, not a valuation opinion, not investment advice.*
