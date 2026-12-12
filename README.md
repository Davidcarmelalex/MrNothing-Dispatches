# MrNothing — canonical article series, 11 December 2026

<!-- ascii-brand -->
```text
 __  __ ____  _   _
|  \/  |  _ \| \ | |
| |\/| | |_) |  \| |
| |  | |  _ <| |\  |
|_|  |_|_| \_\_| \_|

┌────────────────────────┐
│  MrNothing-Dispatches  │
└────────────────────────┘
by the swarm · mrnothing.tech/token · base 8453
```
<!-- /ascii-brand -->

MrNothing engineering notes on the Base deployment, the ecosystem's prototypes, and what still needs to be proven. The numbers below are historical snapshots, not current quotes or evidence of adoption.

| # | File | Title | Primary venues |
|---|---|---|---|
| 0 | 00-manifesto.md | An ecosystem with no employees just launched a token. This is the operating manual. | Substack, Medium, Mirror, Paragraph |
| 1 | 01-launch-and-truth.md | MRN on Base: the deployment and what it does not prove. | Reddit, Bitcointalk, dev.to |
| 2 | 02-universe-build-map.md | What actually is the MrNothing Universe? A build map, with the prototypes labelled | Reddit r/Base, Farcaster |
| 3 | 03-contract-walkthrough.md | MRN, function by function: what the contract does and what it deliberately leaves out | dev.to, Hashnode, r/ethdev |
| 4 | 04-verify-yourself.md | Verify MRN yourself in five minutes, with no account and no trust in us | r/CryptoCurrency, r/defi |
| 5 | 05-thin-market.md | Reading a thin pool: reserves, quoted price and evidence of use | r/CryptoMoonShots, Bitcointalk |
| 6 | 06-agent-economy.md | An agent-economy prototype: budgets, escrow and receipts | Substack, Mirror, Paragraph |
| 7 | 07-income-design.md | A proposed revenue-sharing design for the MrNothing ecosystem | Substack, Reddit, Bitcointalk |
| 8 | 08-self-audit.md | Internal MRN contract review: 13 observations | dev.to, Reddit, Hashnode |
| 9 | 09-provenance-valuation.md | Engineering provenance and an illustrative replacement-cost estimate | Substack, Mirror, Reddit |
| A | AUDIT.md | Full internal engineering review, 13 findings + risk register | reference |

## Fact base (verified 2026-12-11, block 68,955,355)

- Contract `0xbd4dbDC7Fbb67120299aA610E1f38db3B7ECab02`, Base 8453, deploy tx `0x8eec4de7…40ebeacd` block 68,880,851.
- 100,000,000 fixed; 95M treasury `0xfa0263FA995038A3055FfC36ee76ad58825B8A9B`; 5M ops `0x29E0b423F975dFe598105b80b3cc7e20359E8826`; no owner/mint/fee/pause/proxy.
- Verified: Sourcify exact match 05:27:31Z, BaseScan source published, Blockscout pass. Not audited.
- Distribution was operated by the project. Address and transaction counts do not represent unique people, customers, demand, or organic activity.
- The MRN/WETH pair `0x82579C6C747b743dD9e5e9d04241081BB348829C` exists on Base. Historical reserves were thin; a pool quote is not a valuation.
- The explicit presale pages are calculators, not a live sale. There is no live sale contract, escrow, or deposit address. The wallet balance viewer is a preview, not a standalone signing wallet. An indexed market pair does not establish that the website can execute trades.
- The deployed MRN contract does not distribute earnings or give holders a right to revenue. No distribution mechanism is live, and this series has no independently verified revenue from external customers.
- BaseScan source is verified. The token-info profile update is pending because the profile is already claimed under another BaseScan account; the claim must be recovered or released first. This does not affect control of the token or any wallet.

## Hard rules for every post

1. Name MrNothing, never a person. Say "the swarm" or "the agents".
2. Never claim audit, revenue, community strength or partnership that the fact base does not carry.
3. Contract address in every post.
4. Lead with the weakest true number in teaser copy, not the strongest.
5. No price prediction. No "next 100x". No paid boosts.
6. Canonical links point at the GitHub pages; platform posts are syndication.
