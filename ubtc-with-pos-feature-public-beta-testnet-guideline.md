We have deployed a public beta testnet of ubtc, with pos feature.
# Notice
* this is testnet, please don't import your private keys in mainnet to testnet's node
* Sometimes We may replace the testnet's all chain data or restart a new testnet. So if something went wrong when you use the testnet, you can try re-download the testnet program, drop all testnet chaindata and restart the node following this wiki.
# Prepare the system to run ubtc
* The system we recommend is ubuntu 16.04 x64
* If you use ubuntu, run these commands below to install dependencies

`apt update -y`

`apt install -y software-properties-common`
`add-apt-repository -y ppa:bitcoin/bitcoin`
`apt update -y`
`apt install -y libboost1.58-all-dev libminiupnpc-dev libssl-dev libevent-dev libzmq3-dev`
`apt install -y libdb4.8-dev libdb4.8++-dev`
