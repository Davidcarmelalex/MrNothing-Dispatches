# MRN contract: internal engineering review (2026-12-11)

Internal review only. No independent security audit has been published. Source verification is not an audit.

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
| A9 | Low | Classic ERC-20 `approve` race | Inherent to the standard; check allowances explicitly; do not assume an increase or decrease helper exists |
| A10 | Low | No EIP-2612 `permit` | One extra approval transaction per integration; UX cost, not risk |
| A11 | Info | `decimals` is the OZ default 18 | Verified on chain |
| A12 | Info | Checked arithmetic throughout (`0.8.30`), so `sum` cannot silently overflow | Verified by reasoning; requires >2^256 to break, impossible at 100M×1e18 |
| A13 | Info | Custom errors (`Length`, `ZeroAddress`, `CapNotMet`) instead of revert strings | Cheaper deploy, fine |

No Critical, High or Medium findings in the contract itself.

## Where the real risk is (off-contract)

| # | Severity | Risk | Mitigation path |
|---|---|---|---|
| R1 | High | The historical on-chain snapshot showed concentrated holdings in two project addresses; custody arrangements are not independently verified | Review custody and publish a treasury policy |
| R2 | High | The pair had thin reserves in the historical snapshot. Quotes from this pool are not a reliable market valuation. | Report dated reserves, depth and assumptions |
| R3 | Medium | LP tokens (7.2877) sit in the ops hot wallet, unlocked | Locker contract with a published unlock date |
| R4 | Medium | No independent audit, no formal verification, no fuzzing suite | Buy a review before any volume; publish scope and remediation |
| R5 | Medium | No distributor or vesting deployed; the token does not grant holders payout rights | Document the difference between current contract and proposals |
| R6 | Low | Public swap submission can be exposed to MEV | Do not represent private routing or UI checks as verified protection |
| R7 | Low | Token-info profile pending: an existing BaseScan account has already claimed it | Recover or release the claim through BaseScan; separate from source verification |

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

Not a substitute for independent security review. The findings and test assertions reflect the scope of this internal review only.
