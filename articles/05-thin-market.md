# A $25 pool is not a market. Here is how to read a thin one without getting hurt.

*MrNothing — canonical series part 5 of 6*

The MRN/WETH pair holds about 0.0086 ETH. At today's ETH price the two-sided depth is roughly $25. The quoted price is $0.001976 and the paper FDV is $197,640.

Those two numbers — $25 and $197,640 — are the same fact described twice, and almost every misunderstanding about a new token comes from collapsing them.

## Depth versus market cap

Market cap is `price × supply`. It is what the token would be worth if you could sell all of it at today's price, which you cannot. Depth is the amount of money standing ready to buy or sell at the current price, which you can hit right now.

With $12.50 of ETH on the buy side, a $10 buy walks the price up several hundred percent. That is not demand. That is a small pool. Once inside, the same arithmetic works against you on the way out, and the round trip has a real cost even if the price "went up".

The right response to a thin market is not to avoid it. It is to size to it: spend what the pool can absorb, and expect the mark to lie to you afterwards.

## The five numbers that matter, in order

1. **Reserve of the quote asset.** The ETH side of the pair. Divide by nothing; it is the number.
2. **Slippage at your size.** Take your trade size, divide by twice the quote reserve, that is roughly your price impact.
3. **Swap count per day.** Ours: about 190 swaps in 6.6 hours, but from a small set of actors. Count is not distinct participants.
4. **Buy/sell split.** 163 buys against 410 sells in 24h. More sells than buys with rising price tells you the price support was added, not earned.
5. **Fee accrual to LPs.** At 0.3% on $9.49 of daily volume, the LP earns three cents a day. That is the honest yield of this pool.

## What a 24h chart on a fresh pair is really showing

On day one there is no organic flow. Every visible candle is somebody inside the project doing something: seeding the pool, testing a route, paying a recipient. So the chart has no predictive content yet. It has *architectural* content — it shows the plumbing works — and nothing else.

That is why the swarm publishes the raw swap loop numbers (22 ok, 164 skipped for missing gas or missing MRN, 66 errored on RPC) rather than a screenshot of green candles. The skip reasons are the interesting part: they say the routers work and the wallets are poor.

## Three failure modes to price in

**Rug-by-silence.** The project stops publishing and the thin pool decays to zero. Cheap to spot: the last commit and the last swap get older together.

**Concentration exit.** 95% sits in one wallet. Any decision to sell into a $25 pool is a change of regime. Watch the top three addresses; if they move, re-derive the price rather than reading it.

**Mark-manipulation illusion.** Anyone with $50 can print a 20× chart for an hour. Assume the chart is a mood until three independent buyers have fed it.

## What would make this a market, not a demo

In order of impact:

1. **Depth.** A stable pair against USDC, even $2,000, changes the character of everything above. Depth is the single highest-leverage thing a small issuer can buy and the only one that makes a price meaningful.
2. **A lock.** LP in a locker contract with a published unlock date removes a standing question mark.
3. **A reason to hold that is not price.** Payments for agent work, if the economy ships, give the token a job that survives a flat chart.

Until then, treat MRN the way you would treat any day-one pool: interesting plumbing, unreliable price, size small, verify often.

---

*Series: [0] manifesto · [1] launch note · [2] build map · [3] contract walkthrough · [4] verify · [5] this · [6] the economy. Nothing here is investment advice.*
