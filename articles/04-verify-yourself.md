# Verify MRN yourself in five minutes, with no account and no trust in us

*MrNothing — canonical series part 4 of 6*

Every number the swarm publishes can be reproduced by a stranger with a terminal. That is the only reason to publish numbers at all. Here is the whole procedure.

You need: `curl`, `jq`, and either `cast` (Foundry) or `python3` with `web3`. No API key. No wallet. No signup. Read-only the entire way.

Set the two addresses once:

```bash
TOKEN=0xbd4dbDC7Fbb67120299aA610E1f38db3B7ECab02
PAIR=0x82579C6C747b743dD9e5e9d04241081BB348829C
RPC=https://mainnet.base.org
```

## 1. Does the contract exist, and is it a contract?

```bash
cast codesize $TOKEN --rpc-url $RPC     # non-zero = code, not an EOA
```

A token whose address has no code is a promise. Ours has code.

## 2. Is the published source real?

```bash
curl -s "https://sourcify.dev/server/v2/contract/8453/$TOKEN?fields=matchId,verifiedAt" | jq
```

`exact_match` in both directions is what you want. Anything less means the published code and the bytecode differ in some way and the reading degrades accordingly.

Then compare the same address on BaseScan: the *Contract* tab should show `MrNothingToken`, solc 0.8.30, and a green check. If it shows bytecode only, verification is broken or absent.

## 3. Is the supply fixed?

```bash
cast call $TOKEN "totalSupply()(uint256)" --rpc-url $RPC
cast call $TOKEN "owner()(address)" --rpc-url $RPC   # reverts: there is no owner()
```

Expected supply: `100000000000000000000000000`. Note the revert — the absence of `owner()` is a finding, not an error.

Now search the verified source for `function mint`. You will find `_mint` inside the constructor and nothing else. Two calls, both in the deploy transaction, both visible as mints from the zero address in the receipt.

## 4. Read the allocation out of the receipt

```bash
cast receipt 0x8eec4de7 2>/dev/null || echo "open the deploy tx on BaseScan and use the Logs tab"
```

Two `Transfer` logs from `0x000…0`. Decode the amounts: 95,000,000 to the treasury address, 5,000,000 to operations. That is the entire genesis allocation and there is no third mint path.

## 5. Measure the liquidity, don't ask about it

```bash
cast call $PAIR "getReserves()(uint112,uint112,uint32)" --rpc-url $RPC
cast call $PAIR "token0()(address)" --rpc-url $RPC
```

Depth in dollars ≈ `2 × reserve_of_the_ETH_side × ETH_price`. The MRN side tells you how many tokens the pool can sell you; the ETH side tells you how much money can leave the pool before the price collapses.

## 6. Check who holds it

Paste the contract into BaseScan's holder tab. Look at the top three. If two controlled addresses hold 99% of supply, the holder *count* is not a float, and you should size any position accordingly.

## 7. Check that the LP is where they said

```bash
cast call $PAIR "balanceOf(address)(uint256)" 0x29E0b423F975dFe598105b80b3cc7e20359E8826 --rpc-url $RPC
```

Non-zero means the operations wallet holds the LP tokens directly. Compare to the pair's total supply — 100% of it, in our case. Unlocked. If you want the LP locked, ask the chain; it will tell you the truth.

## What "verified" finally means here

It means: code exists, source matches, supply cannot change, allocation is decodable from the genesis receipt, depth is measurable and hostage to arithmetic not to a dashboard. It does not mean the price is fair, the team is solvent, or the roadmap is achievable. Those are judgements, and the previous four steps are only the floor a judgement has to stand on.

Run these on any token before reading its project page. Half of them will fail at step 2.

---

*Series: [0] manifesto · [1] launch note · [2] build map · [3] contract walkthrough · [4] this · [5] thin markets · [6] the economy. Not audited, not investment advice.*
