Most of ubtc's transaction structure is similar to Bitcoin, except for a few more vout script templates and more coinstake transactions.

# Block version

TODO

# Coinstake transaction

TODO


# Contract vout templates

You can visit this link [https://github.com/UnitedBitcoin/UnitedBitcoin/wiki/contract-related-RPC-APIs](https://github.com/UnitedBitcoin/UnitedBitcoin/wiki/contract-related-RPC-APIs) to see the changes in vout template


when you `decoderawtransction` of contract related txhex, you can find some vout type different from that in Bitcoin.

eg. create contract transaction
```
{
    "txid": "65c21f47d4efa7a803ea0a663f2442911145be3441ee6d9ae5aaf00097ee5304", 
    "hash": "768cb114647ede2d73261785f4c9d7862dcdf78684e9f710f956648dc766e915", 
    "version": 2, 
    "size": 6226, 
    "vsize": 6145, 
    "locktime": 0, 
    "vin": [
        {
            "txid": "4c710a02121255081a8ffafde53240972167f9e602178fca52a89d5bac057a34", 
            "vout": 0, 
            "scriptSig": {
                "asm": "00145ededfb175d0c82a1647f65af3bb3aa67ddac5f4", 
                "hex": "1600145ededfb175d0c82a1647f65af3bb3aa67ddac5f4"
            }, 
            "txinwitness": [
                "304402203be200a07c9ec2211c1e6e38fad48441ae7b80340b1b04737758b0b5efd59f2b022079d2aa94921e5ba3c7e52a0a20be3fd3c881fd0c2e8c880b8f48b359153d3c1909", 
                "033e9ed2fa8b12fba19480e832a5e5f6617fb674f1ff1382c1c088f80cda6755b9"
            ], 
            "sequence": 4294967295
        }
    ], 
    "vout": [
        {
            "value": 3.115, 
            "n": 0, 
            "scriptPubKey": {
                "asm": "OP_HASH160 40e2eb9e7d01f0424ca1fdfeaad267114ed7e18c OP_EQUAL", 
                "hex": "a91440e2eb9e7d01f0424ca1fdfeaad267114ed7e18c87", 
                "reqSigs": 1, 
                "type": "scripthash", 
                "addresses": [
                    "2MyAK5GP63nYmG2PV7XvM6gUp6CeVbt767U"
                ]
            }
        }, 
        {
            "value": 0, 
            "n": 1, 
            "scriptPubKey": {
                "asm": "1 bytecode_hex_here 5000 10 OP_CREATE", 
                "hex": "transaction_hex_here", 
                "type": "createcontract" // or "createnativecontract"
            }
        }
    ]
}
```

You can see that there is a contract-related vout type in the vout above, and you can identify from the type whether it is a contract-related vout. The value of vout related to the contract is 0.
The contract-related vout type has the following:
```
"createnativecontract"                   creates a native contract
"createcontract"                         create a contract(both createnativecontract and createcontract are smart contract create vout type)
"upgradecontract"                        upgrade contract
"callcontract"                           call contract
"deposit_to_contract"                    recharge to contract
"spend_contract_balance"                 Withdrawal from contract
"root_state_hash"                        contract global state hash
```

You can also fetch contract related params from vout script. There are more details in page [https://github.com/UnitedBitcoin/UnitedBitcoin/wiki/contract-related-RPC-APIs](https://github.com/UnitedBitcoin/UnitedBitcoin/wiki/contract-related-RPC-APIs)

# Change in fee calculation formula

Bitcoin's transaction fee calculation formula is

```
when tx
    is coinbase transaction  =>   fee = 0
    else                     =>   fee = (sum value of vin outpoints) - (sum value of vout)
```
now ubtc's transaction fee calculation formula is 

```
when tx
    is coinbase transaction  =>   fee = 0
    is coinstake             =>   fee = 0
    else                     =>   fee = (sum value of vin outpoints) + (sum of type "spend_contract_balance" vout's amount in scripts) - (sum value of vout) - (sum of type "deposit_to_contract" vout's amount in scripts)
```

# Gas and GasPrice

there are gas and gas price in contract-related vout scripts. eg `version api_arg api_name contract_address caller_address gasLimit gasPrice OP_CALL ` is script template of type "callcontract" vout

gasPrice's unit is ubtc satoshi, so it's a integer value.