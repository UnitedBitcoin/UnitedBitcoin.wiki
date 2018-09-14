* First refer to the following link to start the ubtc node with rpc
[ubtc-with-smart-contract-feature-guideline](https://github.com/UnitedBitcoin/UnitedBitcoin/wiki/ubtc-with-smart-contract-feature-guideline)

* refer to this link to use gsharpc/gjavac to write and build a smart contract(result is a ***.gpc file)
[https://github.com/UnitedBitcoin/gsharpc](https://github.com/UnitedBitcoin/gsharpc)

* use [ubtc electrum](https://github.com/UnitedBitcoin/electrum) to deploy contract file(***.gpc file) to ubtc. You need have a wallet in the ubtc electrum and have some available utxos in the electrum wallet.

```
steps to create contract in ubtc electrum:

1. click menu "View" in ubtc electrum(you must ensure you have some available utxos in the ubtc electrum wallet)
2. toggle menu item "Show Smart Contract" and now you can see "Smart Contract" tab
3. Go to the smart contract tab, then right click on the tab and select "Create Contract" from the context menu.
4. Now you can see a "Create Smart Contract" dialog
5. select bytecode file(***.gpc file) and select gas limit, gas price, sender address to create the contract
6. click button "Test" and then button "Create" to create your contract
7. wait for next block to find the contract create transaction confirmed

steps to add contract to ubtc electrum and invoke contract in ubtc electrum are similar to the above steps.
```

* if you want to create/invoke contract by ubtc rpc, you can refer to this link: [contract-related-RPC-APIs](https://github.com/UnitedBitcoin/UnitedBitcoin/wiki/contract-related-RPC-APIs)