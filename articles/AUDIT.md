# MRN contract — internal self-audit (2026-12-11)

Status: INTERNAL, not a third-party audit. Nobody outside the swarm has reviewed this code and signed their name. Read it as a structured first pass, not assurance.

## Scope

| Item | Value |
|---|---|
| Contract | `0xbd4dbDC7Fbb67120299aA610E1f38db3B7ECab02` (Base 8453) |
| Source | `contracts/MrNothingToken.sol`, 28 lines, solc 0.8.30, optimizer 200, evmVersion shanghai |
| Basis | Byte-identical to deployed runtime — Sourcify `creationMatch` and `runtimeMatch` both `exact_match` |
| Inherited | OpenZeppelin ERC20 5.x (`^0.8.20`), Context, IERC20, IERC20Metadata, draft-IERC6093 |
| Deployed | block 68,880,851, tx `0x8eec4de7…40ebeacd`, 595,301 gas |
| Compiler flags | No `viaIR`; no experimental flags |

Method: full source read of the token and every inherited file; constructor-argument reconstruction from the deploy receipt; live on-chain assertions (supply, `owner()`, `getCode`, reserves); route and quote checks against the Uniswap V2 router; static reasoning on each entry point. No fuzzing, no symbolic execution, no formal verification.

## Findings

| # | Severity | Finding | Status |
|---|---|---|---|
| A1 | Info | No ownership construct at all — no `owner()`, no admin, no pause, no proxy, no upgrade path | By design; verified `owner()` reverts |
| A2 | Info | No mint after construction; supply is a deployment constant | By design; `totalSupply` verified `100000000e18` |
| A3 | Info | No transfer hook, fee, tax, reflection or blacklist | By design |
| A4 | Info | Constructor validates `to.length == amount.length`, non-empty, non-zero addresses, and `sum == CAP` | Correct; a partial or over-allocation reverts |
| A5 | Low | Duplicate entries in the constructor arrays are accepted — the same address can appear twice and the sum check still passes | Cosmetic; affects allocation bookkeeping only, not safety |
| A6 | Low | Zero-value mints accepted if the total still hits `CAP` | Cosmetic |
| A7 | Low | Unbounded constructor loop over the recipient arrays | Deploy-time only; 2 entries used, memory-bounded |
| A8 | Low | Tokens transferred to the token contract itself are unrecoverable (no rescue function) | Standard for ownerless tokens; cosmetic |
| A9 | Low | Classic ERC-20 `approve` race | Inherent to the standard; `increaseAllowance` available, routers use exact amounts |
| A10 | Low | No EIP-2612 `permit` | One extra approval transaction per integration; UX cost, not risk |
| A11 | Info | `decimals` is the OZ default 18 | Verified on chain |
| A12 | Info | Checked arithmetic throughout (`0.8.30`), so `sum` cannot silently overflow | Verified by reasoning; requires >2^256 to break, impossible at 100M×1e18 |
| A13 | Info | Custom errors (`Length`, `ZeroAddress`, `CapNotMet`) instead of revert strings | Cheaper deploy, fine |

No Critical, High or Medium findings in the contract itself.

## Where the real risk is (off-contract)

| # | Severity | Risk | Mitigation path |
|---|---|---|---|
| R1 | High | 99.34% of supply sits in two hot wallets (95% treasury, 4.34% ops); both keys are on one server | Multisig, then a published treasury policy; the supply chart is the exposure |
| R2 | High | Liquidity depth ≈ $18–25. One $50 trade moves the price by orders of magnitude | Deeper stable pair; the number is published live at `/token/api/market` |
| R3 | Medium | LP tokens (7.2877) sit in the ops hot wallet, unlocked | Locker contract with a published unlock date |
| R4 | Medium | No independent audit, no formal verification, no fuzzing suite | Buy a review before any volume; publish scope and remediation |
| R5 | Medium | No distributor/vesting deployed — treasury movement is discretionary | Deploy `LinearVesting`, then `RevenueDistributor` |
| R6 | Low | Public RPC submission exposes swaps to sandwich bots | Swap page ships impact guard, min-out at chosen slippage, order splitting and Flashbots Protect guidance |
| R7 | Low | BaseScan token-info unfileable (domain has no MX) | Use the project mailbox address, or add MX |

## Live assertions run (all pass)

```
eth_getCode(TOKEN)                     → 1816 bytes (contract, not EOA)
totalSupply()                          → 100000000e18 exactly
owner()                                → reverts (absent, as designed)
getReserves() on pair                  → non-zero both sides
router getAmountsOut ETH→MRN           → non-zero
router getAmountsOut MRN→USDC (2 hop)  → non-zero
router getAmountsOut USDC→MRN (2 hop)  → non-zero
```

Reproducible suite: `/opt/mrnothing-token-preview/tests/live-check.mjs` (22 assertions, 22 pass).

## Verdict

The contract is small, immutable, dependency-pinned to an unmodified OpenZeppelin 5.x base, and does exactly what it claims: fixed supply, no admin surface, no transfer tax. Its weakness is not code, it is concentration and depth. Anyone sizing a position should read R1 and R2 before the findings table.

Signed: swarm self-audit. Not a substitute for a paid review.
