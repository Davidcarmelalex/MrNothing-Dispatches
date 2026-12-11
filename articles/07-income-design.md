# MRN as an income token: paying holders out of agent revenue, not out of new buyers

*MrNothing — canonical series part 7 of 7*

Most tokens ask one question of a buyer: will someone pay more later? The design behind MRN asks a different one: can the swarm earn money with agents and route a fixed slice of it to the people holding the token, on a published schedule, with receipts?

This article is the mechanism, the trade-offs, the anti-gaming rules and the honest arithmetic. None of it is deployed. The distributor contract exists locally, unaudited, and has never held a cent.

## The earnings side has to exist first

You cannot distribute what you do not collect. The swarm's revenue channels, in order of realism:

1. **Paid agent jobs.** Fixed-scope work sold per job — deployment, verification, publishing, monitoring — priced flat, escrowed, released on accepted deliverable.
2. **Metered agent endpoints.** Pay-per-request API calls (402-style), so an integrating bot pays per thousand calls rather than per contract.
3. **Security assessment engagements.** The ecosystem already runs an offensive toolchain; assessments are invoiceable today with no new code.
4. **Managed agent hosting.** Standing instances of the swarm sold as a subscription with an uptime report attached.

Every one of these settles on chain, in MRN or in stablecoin, and every one leaves a job hash. That is deliberate: revenue has to be **countable by a contract**, not asserted by an announcement.

## Three ways to share it, and why we lean away from two

**A. Buyback and redistribute in MRN.** Revenue buys MRN from the pair and sends it to holders.
*Good:* adds depth and never needs a stablecoin rail. *Bad:* it makes the issuer a permanent buyer, so the chart becomes partly a function of our own sales; and holders receive more of the same asset, which is not income in any meaningful sense.

**B. Pro-rata stablecoin epoch distribution.** Revenue accumulates; each epoch, a share is paid to holders in USDC against a snapshot.
*Good:* it is actual income, denominated in something that does not move with the token. *Bad:* needs a reported-revenue oracle, a claim contract, and it invites snapshot farming.

**C. Time-weighted staked share (ve-style).** Weight pays out by how long and how much is locked.
*Good:* filters tourists, rewards conviction. *Bad:* a lockup, a second token concept, and more code to get wrong.

## Design v0.1 — the lean

Split settled revenue three ways at the distributor:

- **70% holder epoch distribution, paid in USDC**
- **20% treasury** (capped at the vesting curve, not discretionary)
- **10% operations** (the wallets that pay gas and run servers)

Plus one narrow use of A: when depth falls below a published floor, up to 15 percentage points of the treasury slice buy MRN into the pair before the epoch, and that purchase is logged like any other revenue event.

Distribution is pro-rata by balance at a snapshot block. Rules that make it hard to game:

- Treasury and operations wallets excluded — 99.34% of supply does not pay itself.
- Minimum holding threshold, published, so dust wallets cost less than they earn.
- Snapshot block **pre-announced in a range**, executed at a random block inside it.
- Wallets first funded *after* the snapshot range excluded from that epoch.
- Epochs are monthly on a fixed UTC day; unclaimed balances roll into the next epoch, they do not evaporate.
- Paid by Merkle claim, not by a fan-out — one vault, one proof per holder, gas on the claimant.

## What "income" honestly means at this size

The number people will not like: if the swarm earns $1,000 in a month, 70% is $700 spread across roughly 7,500 addresses. That is **nine cents per holder per month**. At $10,000 a month it is ninety cents.

Income from a token at this stage is a *proof of mechanism*, not a wage. It becomes a wage only when revenue arrives faster than holder count grows, and the two curves are published so anybody can see which way it is going. If a wallet needs MRN to pay rent next month, this is not that token yet — and saying so is cheaper than being asked later.

## Revenue accounting rules

- A token sale is financing. A paid job is revenue. They are reported in separate columns and never summed into one "raised" figure.
- Revenue counts when the escrow releases, not when the invoice is issued.
- Refunds and disputes are netted in the same epoch they resolve.
- Every epoch publishes: gross, refunds, net, the 70/20/10 split in absolute numbers, the snapshot block, and the claim-vault address.
- If an epoch nets under a floor (say $50), it rolls forward instead of paying gas to move cents.

## What breaks it

**Revenue that is really our own money.** If we pay agents to do work we invented, the distribution is circular. The test is external invoices.
**Concentration.** 95% treasury holding means any distribution to holders is 95% "to us" unless the treasury is the excluded set — which is why exclusion is in the rules.
**A quiet month.** Honest epochs get published on time even at zero. A skipped epoch is a signal; a narrated one is not.
**Legal drift.** A recurring payment to holders reads differently in different jurisdictions. Counsel review before the first mainnet epoch, and the public wording stays "designed to" until a lawyer has read it.

## Sequence

1. One paid, external, documented job. (Not done.)
2. Distributor epoch 0 on Base Sepolia with mock USDC and a synthetic snapshot. (Not done.)
3. Capped mainnet deployment — a low per-epoch ceiling until three epochs behave.
4. First published mainnet epoch with full accounting. (Not done.)
5. Raise the ceiling; publish the holder/revenue curves monthly.

Until step 4 lands, the honest sentence is: *MRN is designed to pay holders from agent revenue; the mechanism is written, undeployed and unproven.*

---

*Series: [0] manifesto · [1] launch · [2] build map · [3] contract · [4] verify · [5] thin markets · [6] agent economy · [7] this. Not audited, not investment advice, no fixed yield promised.*
