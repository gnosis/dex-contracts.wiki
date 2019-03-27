## Batch Wheel (modular batch indexing)

At the moment all requests (Deposits, Withdraws and Limit Orders) are index by a `mapping(uint => BatchObject)`. However, this can be reduced to something like `mapping(uint4 => BatchObject)` by purging all old (finalized slots). This will require special consideration not to overflow a backlog of non-finalized PendingBatches.


## Compact Request Encoding

rather than passing `(uint8, uint8, uint16, uint128, uint128)` then cropping and packing this into `uint256` why not just pass the packed version directly into the function.

## Remove Non-Fatal Validations

Possible examples include validation of 
- registered tokens
- non-zero deposit amounts
- etc...

