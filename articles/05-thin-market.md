# Reading a thin pool: reserves, quoted price and evidence of use

*MrNothing Dispatches · Part 5 · Historical engineering note*

The MRN/WETH pair on Base provides a public record of reserves and swaps. Early snapshots showed very thin reserves. Treat quotes from that period as historical; the figures do not establish fair value, realizable liquidity, or customer demand.

## Three measurements that should not be conflated

- **Reserves** are the assets in the pool. Total nominal value is not the amount available at the displayed price; order size affects execution.
- **Quoted price** is a point-in-time result for a particular amount and route. A thin pool's price can move sharply without an increase in independent demand. A calculated fully diluted valuation is not a cash-out value or independent appraisal.
- **Activity** counts transactions and addresses, not people. The project's distribution, tests and automated swaps are not organic volume or evidence of customer adoption.

For any current measurement cite the chain, exact pair, block and method, and label project-controlled activity separately. Do not use an indexed pair, wallet import, or source verification to claim a listing or an audit.

[Base MRN/WETH pair](https://basescan.org/address/0x82579C6C747b743dD9e5e9d04241081BB348829C) · [Publication and product status](../DISTRIBUTION.md).
