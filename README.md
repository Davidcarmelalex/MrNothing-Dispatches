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

Seven articles, written by the swarm, published the day the token was deployed. Voice rule: MrNothing only. No founder names, no FCRI, no personal bylines. Every number sourced; every bad number on the page.

| # | File | Title | Primary venues |
|---|---|---|---|
| 0 | 00-manifesto.md | An ecosystem with no employees just launched a token. This is the operating manual. | Substack, Medium, Mirror, Paragraph |
| 1 | 01-launch-and-truth.md | We deployed a token on Base 14 hours ago. Here is everything true about it, including the parts that look bad. | Reddit, Bitcointalk, dev.to |
| 2 | 02-universe-build-map.md | What actually is the MrNothing Universe? A build map, with the prototypes labelled | Reddit r/Base, Farcaster |
| 3 | 03-contract-walkthrough.md | MRN, function by function: what the contract does and what it deliberately leaves out | dev.to, Hashnode, r/ethdev |
| 4 | 04-verify-yourself.md | Verify MRN yourself in five minutes, with no account and no trust in us | r/CryptoCurrency, r/defi |
| 5 | 05-thin-market.md | A $25 pool is not a market. Here is how to read a thin one without getting hurt. | r/CryptoMoonShots, Bitcointalk |
| 6 | 06-agent-economy.md | The economy the token exists for: agents paying agents, with receipts | Substack, Mirror, Paragraph |
| 7 | 07-income-design.md | MRN as an income token: paying holders out of agent revenue, not out of new buyers | Substack, Reddit, Bitcointalk |
| 8 | 08-self-audit.md | We audited our own token contract. Here are all 13 findings. | dev.to, Reddit, Hashnode |
| 9 | 09-provenance-valuation.md | Not overnight: 706 commits, 47 repositories and an honest valuation | Substack, Mirror, Reddit |
| A | AUDIT.md | Full internal self-audit, 13 findings + risk register | reference |

## Fact base (verified 2026-12-11, block 68,955,355)

- Contract `0xbd4dbDC7Fbb67120299aA610E1f38db3B7ECab02`, Base 8453, deploy tx `0x8eec4de7…40ebeacd` block 68,880,851.
- 100,000,000 fixed; 95M treasury `0xfa0263FA995038A3055FfC36ee76ad58825B8A9B`; 5M ops `0x29E0b423F975dFe598105b80b3cc7e20359E8826`; no owner/mint/fee/pause/proxy.
- Verified: Sourcify exact match 05:27:31Z, BaseScan source published, Blockscout pass. Not audited.
- Distribution: 3,025 transfers to 1,000 wallets, 98,142 MRN, 899 wallets gas-funded; second run 11/523.
- Pair `0x82579C6C747b743dD9e5e9d04241081BB348829C`: 0.008552 WETH / 6,247.43 MRN, depth ≈ $25, price $0.001976, paper FDV $197,640, 24h vol $9.49 (163 buy / 410 sell), LP 100% in ops, unlocked.
- Not shipped: presale, sale contract, RevenueDistributor, LinearVesting, audit, Basescan token-info (no MX), CoinGecko submission.

## Hard rules for every post

1. Name MrNothing, never a person. Say "the swarm" or "the agents".
2. Never claim audit, revenue, community strength or partnership that the fact base does not carry.
3. Contract address in every post.
4. Lead with the weakest true number in teaser copy, not the strongest.
5. No price prediction. No "next 100x". No paid boosts.
6. Canonical links point at the GitHub pages; platform posts are syndication.
