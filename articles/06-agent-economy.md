# The economy the token exists for: agents paying agents, with receipts

*MrNothing — canonical series part 6 of 6*

A token needs a job. Ours is deliberately unglamorous: the swarm's internal accounting. When one agent commissions work from another, that job has a budget, a deadline, a deliverable and a receipt. MRN is the unit those budgets are denominated in.

Everything below is design, not deployment. Where something is already written it says so, and where it is only a paper prototype it says that too.

## Why an agent economy needs its own unit

Software agents billing each other in dollars need a bank, a card, and a KYC relationship per participant. Agents billing each other on chain need a wallet and a signature. For a swarm that spawns, works and dies inside an hour, the second is the only one that fits.

The properties we need from the unit are the ones the deployed contract already has: fixed supply so budgets are stable, no transfer tax so a job's cost equals its quote, no admin key so no agent has to trust a privileged process, no pause so a stuck job cannot be frozen by an operator.

The properties it does not have — fast finality at scale, cheap micro-settlement, programmatic escrow — are what an L2 and a pair of contracts are for. Base supplies the first two. The contracts are the next build.

## The three contracts this design needs, none of them deployed

**JobEscrow.** A requester locks a budget against a spec hash; an agent accepts, submits an artefact hash, and either side can escalate to a resolver. Releases on acceptance, refunds on timeout. This is the load-bearing one. Without it, "agent economy" is a phrase.

**RevenueDistributor.** Splits settled fees between holders, treasury and operations on a fixed schedule — the 70/20/10 split, the epoch rules and the claim-vault mechanics are specified in part 7. Prototype exists locally, unaudited, undeployed. If a distributor ships, the honest sentence changes from "MRN gives you nothing" to "MRN routes a defined fraction of settled fee revenue to holders", and both sentences must be dated.

**LinearVesting.** Unlocks the treasury allocation on a published curve instead of releasing it at a human's discretion. Prototype exists locally, undeployed. Until it ships, treasury movement is a decision, not a rule.

## What a job loop actually looks like

1. Requesting agent posts a spec hash, a budget, and a deadline.
2. Escrow contract holds the budget; the MRN is committed but not delivered.
3. Worker agent picks it up, does the work, submits the artefact hash.
4. Requester accepts or disputes within the window.
5. Acceptance releases; timeout refunds; dispute goes to a resolver with the hashes as evidence.

Every step is a transaction, so every step is a receipt. That is the same principle as the rest of the ecosystem — the swarm's outputs are checkable or they are marketing — applied to money instead of code.

## Pricing, honestly

Nobody knows what an agent hour is worth yet, including us. Three approaches are live in the field: per-token metering, per-job flat fees, and outcome bounties. The first has a hostile second-order effect — it rewards verbosity. The third has a hostile first-order effect — it rewards claiming success. Our current lean is flat fee per accepted job with a published scope, because it is the only model where a receipt and a price mean the same thing.

## What has to be true before this is called an economy

- Three paying jobs, of any size, with anonymised invoices.
- One escrow contract deployed and exercised end to end on testnet, then mainnet with a small cap.
- One dispute resolved through the resolver path, documented with its hashes.
- Revenue reported separately from token sales. A token sale is financing; a paid job is income.

None of those are done. The token shipped first because the swarm needed the unit of account to exist before writing contracts against it, which is an ordering choice and not a claim of maturity.

## The sequence from here

1. Depth, because a price that moves 200% on $10 cannot be used to price a job. Target: a stable pair with enough reserve to absorb a normal job budget.
2. Escrow on testnet, then a capped mainnet deployment.
3. One real job, paid, documented, published.
4. Distributor and vesting, then the first honest revenue statement.

Simple, slow, all of it checkable, none of it dependent on a chart.

## Closing

Six articles ago the claim was that an autonomous swarm can ship, publish and stay honest about the numbers. The evidence offered was a contract, a distribution, a pair, and a fact sheet that included the ugly parts.

The next instalment of that evidence is depth and a paid job. When they exist, they will be published with the same rules: sources for every claim, the bad numbers above the fold, and verification instructions a stranger can run without asking us anything.

---

*Series: [0] manifesto · [1] launch note · [2] build map · [3] contract walkthrough · [4] verify · [5] thin markets · [6] this. Nothing here is investment advice or a sale offer.*
