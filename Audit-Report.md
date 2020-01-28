# Audit report - Gnosis dƒusion decentralised token exchange

## Files

Following files from this repository:

https://github.com/gnosis/dex-contracts/commit/949f2e2f9d05a3570cb4dd5f4d1d54ecd5f5c009

- /contracts/BatchExchange.sol
- /contracts/EpochTokenLocker.sol
- /contracts/libraries/TokenConservation.sol

plus following libraries

- @gnosis.pm/solidity-data-structures/contracts/libraries/IdToAddressBiMap.sol
- @gnosis.pm/solidity-data-structures/contracts/libraries/IterableAppendOnlySet.sol
- @gnosis.pm/owl-token/contracts/TokenOWL.sol

## Issues

### 1. Mix of an account address provided through a method argument through `msg.sander` allows bypassing of withdrawal lock

#### type: security / severity: critical

Function `withdraw` of `TokenConservation.sol` contains `msg.sender` in a check on `line 107` while the rest of the function works with `user` variable that is one of the function's arguments. This oversight allows malicious attacker to bypass token withdraw lock that si critical for the correct functioning of the system.

#### fixed

The issue was fixed in this commit: https://github.com/gnosis/dex-contracts/pull/399/commits/256eaf71975b4d22b41d2a2bec517b6ed714c705

### 2. Balances that are prepared for withdrawal in the current batch can still be traded but are not considered in calculation of `disregarded utility` compromising the system of incentives

#### type: flawed incentives / severity: medium

While `subtractBalance` used on `line 351` of `BatchExchange.sol` can reduce the user's balance below the amount that he requested for withdrawal in current batch, `getBalance` on `line 706` considers this amount as if it was already withdrawn, leading to an inconsistency between the amount of tokens that the system thiks are available for the trade in it's disregarded utility calculation and actual available tokens. This might allow some users to "hide" the actual amount of tokens available for sale from the system leading to a better position in the context of "market orders".

#### fixed

The issue was fixed and is no longer present in this commit: https://github.com/gnosis/dex-contracts/commit/cd6dfb291262a890018498be05a58ab50e47d312

### 3. Disregarded utility penalty can by bypassed if users split their orders into multiple ones with smaller volume

#### type: flawed incentives / severity: medium

Traders can allow solvers to bypass penalty for solutions that don't use all tradable volume at provided prices by splitting their orders into multiple smaller ones since the system only considers unused volumes in orders that are part of the trade and not all orders available in the batch.

#### addressed

In theory, we would like to calculate the disregarded utility over all orders. Unfortunately, this is not in scope for the first MVP. We are aware that there are different methods in order to benefit from this imperfection.

### 4. IdToAddressBiMap library has an overflow issue leading to unexpected behavior

#### type: unexpected behavior / severity: major

`IdToAddressBiMap` has an overflow issue in the insert function that leads to malformed state when uint16(-1) is provided as id , this issue is not exploitable in the context of the audited contracts but might be in future uses.

#### fixed

The issue was fixed and is no longer present in this commit: https://github.com/gnosis/dex-contracts/commit/cd6dfb291262a890018498be05a58ab50e47d312

### 5. First return value of `getTradedAmounts` is just a copy of first argument and doesn't seem necessary.

#### type: efficiency / severity: minor

#### addressed

Yes, returning the buyAmounts is not necessary. We decided to stick with the current implementation, as it enhances the readability of the code

### 6. Passing an array to `TokenConservation.init` is unnecessary

#### type: efficiency / severity: minor

#### addressed

We decided to stick with the current implementation in order to keep the logic for the token conservation data creation encapsulated in TokenConservation library. The compiler undoes this implementation detail and our implementation does not cost more gas.

### 7. `lastCreditBatchId` is not reverted in `undoCurrentSolution`.

#### type: usability / severity: minor

#### addressed

We decided against a reversion of the `lastCreditBatchId`, in case a better solution is submitted for the current batch. We believe that it is very unlikely that a user would benefit from this reversion. They would only benefit if they were intending to withdraw immediately tokens, which they traded in a previous solution of the current batch, but not in the most recent solution. In the end we pefer the simplicity of the contract over the very unlikely potential troubles involved.
