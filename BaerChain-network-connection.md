#### 1、Required configuration file：
(1)config.json  
(2)accountJson.json  
Description：config.json content some configuration of the chain，accountJson.json deploy the private key of your own outbound account
#### 2、start cmd：
`./brcd --config config.json --accountJson accountJson.json -d ../data/data --db-path ../data/db -v 2 --listen 30040 --http_port 8081 --mining 1 --address 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec`  
Description：-d The path is the location where the chain information is saved.，--db-path Where the chain data is saved，-v Log level after startup，--listen For the port of the chain data transmission, the following node connection is the port used.，--http_port For the port used by the rpc interface, send a command to the node through this port.，--mining Whether to start the block, 1 means start, 0 means not start，--address Is the address of the self-blocking account, if the currently configured node does not need to be blocked，--mining and --address Can not write 
#### 3、get own NoedID
`curl -d '{"jsonrpc":"2.0","id":19,"method":"admin_nodeInfo","params":[]}' http://10.0.0.41:18081`  
Description：What needs to be changed is ip address and rpc port，Change to your own node。The "enode" field in the received data is the request NodeId。Need to pay attention here，When the ip address in the enode field is all 0, when it needs to be connected by other nodes, you need to change the ip address of all 0s to the ip address that the other party can access.。  
#### 4、connect other node
`curl -d '{"jsonrpc":"2.0","id":9,"method":"admin_addPeer","params":["enode://715ac48afc2f2d30bb33608425e6e40473a2e2eb750fcdd75836367e6c2dba497268a59b91bb8e326e70187c7e4539fe6cbe715e72bebf471c9d828e6d9a200d@10.0.0.41:30031"]}' http://10.0.0.41:18122`  
Description：Need to change the params to the node id that needs to be connected, and then change the ip address and port behind http to the ip of its own node and the port of its own rpc.  

config.json
```json
{
  "sealEngine":"SHDpos",
  "params": {
    "accountStartNonce": "0x00",
    "networkID": "0x0",
    "chainID": "0x0",
    "maximumExtraDataSize": "0x20",
    "minGasLimit": "0x1388",
    "maxGasLimit": "7fffffffffffffffffffff",
    "dposEpochInterval": 0,
    "dposVarlitorInterval":1000,
    "dposBlockInterval": 1000
  },
  "genesis": {
    "nonce": "0x0000000000000042",
    "difficulty": "0x200",
    "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "author": "0x0000000000000000000000000000000000000000",
    "timestamp": "0x00",
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "extraData": "0x11bbe8db4e347b4e8c937c1c8370e4b5ed33adb3db69cbdb7a38e1e50b1b82fa",
    "gasLimit": "0x0xffffffffffffffffffffffffffffff",
    "sign":"0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  },
  "accounts":{
    "000000000067656e657369735661726c69746f72":{
        "genesisVarlitor": [
            "042610e447c94ff0824b7aa89fab123930edc805",
            "e523e7c59a0725afd08bc9751c89eed6f8e16dec"
            ]
    },
    "0000000067656e6573697343616e646964617465":{
        "genesisVarlitor": []
    }
 "00000000000000000000000000000000766f7465":{
            "currency":{
                "cookies": "0",
                "fcookie": "29000000000000000000000000",
                "brc": "29000000000000000000000000"
            }
    },
    "042610e447c94ff0824b7aa89fab123930edc805":{
           "currency":{
                "cookies": "100000000000000000000",
                "brc": "1000"
           }
    },
    "482e491c48d6f6138b181318faa191f71054d0b5":{
           "currency":{
                "cookies": "100000000000000000000",
                "brc": "1000"
           }
    }

}
}

```
accountJson.json
```json
{
  "account":["3AkfCdQgj3cac7JfXfs16gTNGcUgz8HXFJxedjXdDnxM",
	  "8EX26raBp7L4YbDpWKbkGMgWewwcDyVFr8UGHdjCzJoL"]
}

```

Attachment: Description of the config.json field  
"sealEngine"：Consensus algorithm  
"accountStartNonce"：Account start nonce value  
"networkID"：network id  
"chainID"：chain id  
"maximumExtraDataSize"：Maximum number of bytes of additional data  
"minGasLimit"：Minimum transaction cost in the block  
"maxGasLimit"：Maximum transaction cost in the block  
"dposEpochInterval"：Block cycle duration event 0: indicates permanent  
"dposVarlitorInterval"：create a block node use time  
"dposBlockInterval"：Out of a block for the longest time  
"genesis"：Indicates information inside the creation block  
"nonce"：Random number, corresponding to the creation block Nonce field  
"difficulty"：The difficulty factor corresponds to the Difficulty field of the creation block. When building a private chain, you need to choose the appropriate difficulty value according to the situation, in order to adjust the block.  
"mixHash"：A hash value corresponding to the Mix Digest field of the creation block. Together with the nonce value, it has been proved that enough calculations have been made on the block.  
"author"：An address, the address of the creator of the creation block  
"timestamp"：UTC timestamp, corresponding to the creation zone block Time field  
"parentHash"：a hash, the hash of the parent node of the creation block  
"extraData"：Additional data, corresponding to the creation block Extra field  
"gasLimit"：Fuel cap, corresponding to the creation zone block GasLimit field  
"sign"：Signature, the creation block is 130-bit 0  
"accounts"：000000000067656e657369735661726c69746f72 The genesisVarlitor under this address is the address for the block. The genesisVarlitor under the address 0000000067656e6573697343616e646964617465 is the address for the spare block.

"currency":set currency.(brc:Chain currency，cookies：Fuel coin，fcookie：Frozen fuel coin)