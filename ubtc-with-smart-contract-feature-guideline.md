# Notice

* It is recommended to test on the testnet chain before using the contract feature on the mainnet chain.

# Start the ubtc node with rpc
* cd to the directory where `ubcd-test` exists
* Run `./ubcd -datadir=<real-path-to-datadir> -rpcuser=<your rpc username> -rpcpassword=<your rpc password>-rpcport=60000 -rpcallowip=127.0.0.1/32 -port=18333 -txindex -server -contractprint`    If you want to run in daemon, just add argument `-daemon` to this command

* Wait some time to sync chain data from the ubtc network. and you can `./ubc-cli -rpcuser=user -rpcpassword=password -rpcport=60000 getblockcount` to getthe current block count of you node
* Now you joined the mainnet of ubtc successfully.

# Usage
* You can refer to the documentations in the wiki to use smart contract on ubtc. [contract-related-RPC-APIs](https://github.com/UnitedBitcoin/UnitedBitcoin/wiki/contract-related-RPC-APIs)
