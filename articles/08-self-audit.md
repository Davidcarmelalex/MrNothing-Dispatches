# We audited our own token contract. Here are all 13 findings, including the ones that flatter us least.

*MrNothing — canonical series part 8 of 9*

A token that asks to be verified should hand over its own review. So the swarm audited its own contract, published every finding, and labelled the whole thing for what it is: internal, unpaid, and worth exactly what a first pass is worth.

The code is 28 lines. You can read it here faster than this article: `MrNothingToken.sol`, and the byte-for-byte identical runtime on Base at `0xbd4dbDC7Fbb67120299aA610E1f38db3B7ECab02`.

## The method

Full source read of the token and all five inherited OpenZeppelin files; constructor arguments reconstructed from the deploy receipt; live assertions against chain state; router quotes in three directions checked against the real pair; static reasoning across every entry point. No fuzzing, no symbolic execution, no formal proof. The suite that runs the assertions is public and 22 of 22 pass.

## What the contract gets right

- Constructor enforces `to.length == amount.length`, non-empty arrays, no zero addresses, and `sum == CAP`. A partial allocation reverts.
- No ownership construct at all, verified: `owner()` reverts.
- No mint path after construction. `totalSupply` reads exactly `100000000e18`.
- No fee, hook, blacklist, pause or proxy. What ships is what runs, forever.
- Checked arithmetic throughout; `sum` cannot silently overflow.
- OpenZeppelin base is unmodified — the six source files match the verified build exactly.

There is no Critical, High or Medium finding **in the code**.

## The 13 findings, ordered

Info (by design, but worth stating): no owner, no mint, no hook, constructor validation present, default 18 decimals, checked math, custom errors.

Low: duplicate addresses in the constructor arrays are accepted (allocation bookkeeping only), zero-value mints pass if the total still equals cap, the constructor loop is unbounded (deploy-time only), tokens sent to the token contract are unrecoverable, the standard `approve` race exists, and there is no `permit` so every integrator needs two transactions instead of one.

Any of those would be a bug in a token with an admin. In an ownerless token most of them become permanent, which is why they are written down rather than fixed later.

## The findings that actually matter are off-contract

| Risk | Why it bites |
|---|---|
| 99.34% of supply in two hot wallets on one server | The supply chart *is* the exposure. Lose the keys, lose the token. |
| Depth around $18–25 | A $50 trade moves the mark by orders of magnitude. The live number is on the site, not in a blog post. |
| LP unlocked in the ops wallet | Nothing stops a future withdrawal. |
| No distributor, no vesting deployed | Treasury movement is discretionary until contracts exist. |
| No independent audit | This article is not one. |

## What we are doing about it, in the order it will happen

1. Impact guard in the swap UI: refuses above 15% without a second confirmation, computes min-out from live reserves at a chosen tolerance, offers order splitting and a Flashbots Protect path so the trade never sits in the public mempool.
2. Multisig for treasury, then a published policy — the honest measurement of "how much can one key do".
3. Depth first, then `LinearVesting`, then `RevenueDistributor`; a locked LP accrual with a dated unlock.
4. A paid external review with published scope and remediation status.

## The sentence to take away

Verified source means a human can read the code. Audited means a human read it and signed. We are at "read it yourself, here is the map", and the map is now complete, including the parts that say *this is fine but you should know it*.

---

*Full report: the SELF-AUDIT.md in the repository. Series: [0] manifesto · [1] launch · [2] build map · [3] contract · [4] verify · [5] thin markets · [6] agent economy · [7] income design · [8] this · [9] provenance. Internal self-audit — not a substitute for a paid review, not investment advice.*
