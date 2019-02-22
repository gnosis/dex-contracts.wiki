Most, if not all of these commands will require one to run Environment Setup (which registers accounts and tokens on the contract and funds each of the accounts for all the tokens)
```sh
truffle migrate
npm run setup
```

## Claim Withdraw
The following example demonstrates usage of many different scripts. Although here they are run with `npx truffle exec` they are also part of the node package and can be run with `npm run`.

```sh
npx truffle exec scripts/deposit.js  1 1 1
npx truffle exec scripts/deposit.js  1 2 1
npx truffle exec scripts/mine_blocks.js  20
npx truffle exec scripts/apply_deposits.js  0 0x0 0x0
npx truffle exec scripts/apply_deposits.js  1 0x0 0x0
npx truffle exec scripts/request_withdraw.js  1 1 1
npx truffle exec scripts/request_withdraw.js  1 2 2
npx truffle exec scripts/mine_blocks.js  20
npx truffle exec scripts/apply_withdrawals.js  0 0x0 0x0
npx truffle exec scripts/apply_withdrawals.js  0 0x39da249ab5f6f35898571f1351320f1042414ebfc22fa2666cfed72683d1e958 0x0
# [Generic Claim]
npx truffle exec scripts/claim_withdraw.js 1 1 1
# [Invalid: Will fail]
npx truffle exec scripts/claim_withdraw.js 1 1 2
# [Double Claim: Will fail]
npx truffle exec scripts/claim_withdraw.js 1 1 1
```
