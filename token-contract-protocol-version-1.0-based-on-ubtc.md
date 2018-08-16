This is a proposal of token contract protocol based on ubtc's smart contract feature.

Token contract need to have somed fixed-name apis, and some fixed-format events that will be thrown from token contract.

# contract name

* contract's creator can upgrade contract to named-contract, which has a unique name in ubtc. Token contract's creator can use contract's name as token name if they want.

# Events
* Locked(lockAmount)
* Unlocked("from_address,lockedAmount")
* Approved(json string of {from: authorizerAddress, spender: spenderAddress, amount: amount})
* Transfer(json string of {from: fromAddress, to: toAddress, amount: transfer amount, memo: memo string})
* Inited(totalSupply)
* Minted(newTotalSupply)
* Destroyed(newTotalSupply)

# APIs

* precision: offline api to return the precision of this token. Precisions are suggested to be integers like `100`, `10000`, `100000`, etc.
* totalSupply: offline api to return total supply of this token, with precision. If precision is 100, and totalSupply api returns 10000, then the real total supply of this token is 100.00.
* isAllowLock: optional offline api to check whether token owners can lock tokens which they owned.
* balanceOf(userAddress: string): offline api to query token owner's balance of this kind token.
* transfer("to_address,integer_amount[,memo]"): api to transfer token from one address to another
* transferFrom("fromAddress,toAddress,amount(with precision)[,memo]"): If user A approved some tokens to user B(caller), then B can use this api to transfer some approved tokens to other user C. This api will reduce the remaining approved balance of B from A.
* approve("spenderAddress,amount(with precision)[,memo]"): api to allow user A(caller) approved some balance to other user B. This api can directly allow A change the approved balance of B from A.
* approvedBalanceFrom("spenderAddress,authorizerAddress"): offline api to query approved balance of spenderAddress, which is approved from authorizerAddress.
* allApprovedFromUser(fromAddress: string): offline api to query all approved balance of fromAddress
* lock("amount(with precision),unlockBlockNumber"): optional api to allow caller lock tokens he/she owned until block number #unlockBlockNumber. User can only have one locked order at the same time.
* unlock: optional api to allow caller unlock token his/her owned when these tokens can be unlocked(when meet unlock conditions)
* lockedBalanceOf(ownerAddress: string): optional offline api to query locked balance of ownerAddress

# Other constraints

* Apis of `transfer`, `approve`, `transferFrom` only can be invoked directly by user. They should not be called by other contracts
* deposit to token contract need to be forbidden if you don't want receive money from users of this contract
