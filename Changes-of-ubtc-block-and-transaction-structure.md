Most of ubtc's transaction structure is similar to Bitcoin, except for a few more vout script templates and more coinstake transactions.

# Block version

* add 2 version define:
```
pow: 0x02000000
pos: 0x01000000
```
* If you own a miner pool,the pool can call rpc interface 'getblocktemplate',if your pool use the block version in the response,it is ok;if your pool confirm the block version itself,please execute operator 'pool block verion | 0x02000000'
* If you want to determine whether a block is a POS block,you can check the result of 'block version & 0x01000000' whether is not 0.

# Coinstake transaction

* only POS block have coinstake transaction

* Coinstake tx must be the second tx of a block,and its vin.size must be 1,vout.size must be 2,the first vout must be null;the structure of coinstake like below:
```
{
      "txid": "7fe69de4ec9065aa1771ae7523abf08aa9099c336a621a47d5007bc99d456d3b",
      "hash": "7fe69de4ec9065aa1771ae7523abf08aa9099c336a621a47d5007bc99d456d3b",
      "version": 2,
      "size": 92,
      "vsize": 92,
      "locktime": 0,
      "vin": [
        {
          "txid": "05aeb5167726183fe50dac60306980a8a66a74c60b6fddb88ac67a209e22d0d3",
          "vout": 0,
          "scriptSig": {
            "asm": "",
            "hex": ""
          },
          "sequence": 4294967295
        }
      ],
      "vout": [
        {
          "value": 0.00000000,
          "n": 0,
          "scriptPubKey": {
            "asm": "",
            "hex": "",
            "type": "nonstandard"
          }
        },
        {
          "value": 50.00000000,
          "n": 1,
          "scriptPubKey": {
            "asm": "OP_HASH160 ca0a9f81c376cf9e5445a18fef48362b371496b9 OP_EQUAL",
            "hex": "a914ca0a9f81c376cf9e5445a18fef48362b371496b987",
            "reqSigs": 1,
            "type": "scripthash",
            "addresses": [
              "2NBfXD8wpmLyVqNpnxPqAqn8g5DN6fQRbdk"
            ]
          }
        }
      ],
      "hex": "0200000001d3d0229e207ac68ab8dd6f0bc6746aa6a880693060ac0de53f18267716b5ae050000000000ffffffff0200000000000000000000f2052a0100000017a914ca0a9f81c376cf9e5445a18fef48362b371496b98700000000"
    }
```

# Start POS mining

only utxos with coin age great than 4800 can be used to POS mine. If you want to start POS mining, you can add `-staking` argument to `ubcd` program.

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
                "type": "createcontract"
            }
        }
    ]
}
```

You can see that there is a contract-related vout type in the vout above, and you can identify from the type whether it is a contract-related vout. The value of vout related to the contract is 0.
The contract-related vout type has the following:
```
"createnativecontract"                   creates a native contract
"createcontract"                         create a contract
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

# getblocktemplate response

`getblocktemplate` rpc is only be used in POW mining.

Three new properties named "coinbase", "default_root_state_hash" and "allow_contract" are added to response of `getblocktemplate` with format like:

```
"coinbase": {
    "data": coinbase-tx-hex-string,
    "txid": tx-id,
    "hash": tx-hash
  },
"allow_contract": true when after contract-fork height,
"default_root_state_hash": rootstatehash output script hex (simular to "default_witness_commitment")
```

"coinbase" property contain a pre-generated coinbase transaction with `rootstatehash` and `witness commitment` outputs (parameter `{"rules":["segwit"]}` required for `witness commitment` output), decoded tx structure looks like:

```
vin: ... (like btc)
vout: [
{
  value: reward value,
  scriptPubKey: [OP_TRUE]
},
{
  value: 0,
  scriptPubKey: [rootstatehash(string chars array), OP_ROOT_STATE_HASH(0xf9)]
},
 ... some other outputs
]
```

If use this pre-generated coinbase tx, POW mining pool should replace the first tx output.

# How to get coinbase or rootstatehash from block template

There are "default_root_state_hash" and "allow_contract" properties in response of rpc getblocktemplate, with format like:

```
  "allow_contract": true when after contract-fork height,
  "default_root_state_hash": rootstatehash output script hex (simular to "default_witness_commitment")
```

If a POW pool generates the coinbase transaction by itself, it just need to add `default_root_state_hash` as the second output of its coinbase tx (simular to adding `default_witness_commitment`).

Notice: the length of `default_root_state_hash` is not fixed, it may be 66 bytes (132 hex characters: "......f9") or 2 bytes (4 hex characters: "00f9", means empty root state hash).

And, there are a pre-generated coinbase transaction in "coinbase" property, which format like:

```
"coinbase": {
    "data": coinbase-tx-hex-string,
    "txid": tx-id,
    "hash": tx-hash
  }
```

You can use `decoderawtransaction` rpc or decode manually to get detail of the coinbase tx.

There are some vouts in the coinbase. First is a dummy reward output (you must replace it or you may lost your reward). Second is the rootstatehash output (after contract fork height). And the third (if exists) is the witness commitment output (if parameter `{"rules":["segwit"]}` passed).

Example of the rootstatehash output:
```
{
      "value": 0.00000000,
      "n": 1,
      "scriptPubKey": {
        "asm": "63643337386238613335653764623466356636343562303833396130373635613661326637613064343338663565626432653638663036323633313832333034 OP_ROOT_STATE_HASH",
        "hex": "4063643337386238613335653764623466356636343562303833396130373635613661326637613064343338663565626432653638663036323633313832333034f9",
        "type": "root_state_hash"
      }
    }
```

and some other outputs(because of witness).

You can find rootstatehash vout above with type "root_state_hash", and the rootstatehash value is the vout-script except for the ending byte 0xf9

# How to construct coinbase tx with miner's scriptPubKeyIn

refer to rpc `getcoinbase` in wiki [https://github.com/UnitedBitcoin/UnitedBitcoin/wiki/contract-related-RPC-APIs](https://github.com/UnitedBitcoin/UnitedBitcoin/wiki/contract-related-RPC-APIs)

eg.
```
ubc-cli getcoinbase a9149ec68c9a8faec746c062d0cd1a9bc3d064822fb387 020000000001010000000000000000000000000000000000000000000000000000000000000000ffffffff0402840400ffffffff0300e1f5050000000001510000000000000000424063643337386238613335653764623466356636343562303833396130373635613661326637613064343338663565626432653638663036323633313832333034f90000000000000000266a24aa21a9ede2f61c3f71d1defd3fa999dfa36953755c690689799962b48bebd836974e8cf90120000000000000000000000000000000000000000000000000000000000000000000000000
```