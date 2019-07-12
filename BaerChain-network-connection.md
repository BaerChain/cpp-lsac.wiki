#### 1、Required configuration file：
* genesis.json  
* config.json 
> Description：

> (1) genesis.json  content some configuration of the chain

> (2) config.json  deploy the private key of your own outbound account

#### 2、start cmd：
* ./brcd --config config.json --accountJson accountJson.json -d ../data/data --db-path ../data/db -v 2 --listen 30040 --http_port 8081 --mining 1 --address 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec --node-key 4tAUjwA4guRhYArjiJ9JVf7QTmNLjinc3UfChccJF6tC

* Description：
```
-d          : The path is the location where the chain information is saved.，
--db-path   : Where the chain data is saved，
-v          : Log level after startup
--listen    : For the port of the chain data transmission, the following node connection is the port used
--http_port : For the port used by the rpc interface, send a command to the node through this port
--mining    : Whether to start the block, 1 means start, 0 means not start
--address   : Is the address of the self-blocking account, if the currently configured node does not need to be blocked
--node-key  : chain's nodeId private_key，If there is no write, the last nodeId started is used, and if there is no write, the chain randomly generates the nodeId 
--mining    : [may not write] 
--address   : [may not write]
--node-key  : [may not write]
```
#### 3、get own NoedID
* instruction
> curl -d '{"jsonrpc":"2.0","id":19,"method":"admin_nodeInfo","params":[]}' http://10.0.0.41:8081
* result 
 ```
{
    "id":19,
    "jsonrpc":"2.0",
    "result":{
        "enode":"enode://242150460fb354a98a107fc9c8c08e6376bfdf8880474df52b6676f8e36b0c52ae5a8f1e15e4985cccd14880ba119fccc9ceda37ad58699e980e2ae968305dfd@0.0.0.0:0",
        "id":"242150460fb354a98a107fc9c8c08e6376bfdf8880474df52b6676f8e36b0c52ae5a8f1e15e4985cccd14880ba119fccc9ceda37ad58699e980e2ae968305dfd",
        "ip":"0.0.0.0",
        "listenAddr":"0.0.0.0:0",
        "name":"brcd/0.9.0/Linux/GNU7.3.0/Debug",
        "ports":{
            "discovery":0,
            "listener":0
        },
        "protocols":{
            "brc":{}
        }
    }
}
```
* Description：
> (1) What needs to be changed is ip address and rpc port，Change to your own node

> (2) The "enode" field in the returned data is the node id of the requested address.

> (3) Note: when the IP addresses in the enode field are all 0, the IP address that is all 0 should be changed to the IP address that can be accessed by the other party when it needs to be connected by other nodes.
 
#### 4、connect other node
* curl -d '{"jsonrpc":"2.0","id":9,"method":"admin_addPeer","params":["enode://242150460fb354a98a107fc9c8c08e6376bfdf8880474df52b6676f8e36b0c52ae5a8f1e15e4985cccd14880ba119fccc9ceda37ad58699e980e2ae968305dfd@10.0.0.41:30031"]}' http://10.0.0.41:18122
 
> Description：Need to change the params to the node id that needs to be connected, and then change the ip address and port behind http to the ip of its own node and the port of its own rpc.  

genesis.json
```json
{
  "sealEngine":"SHDpos",
  "params": {
    "accountStartNonce": "0x00",
    "networkID": "0x0",
    "chainID": "0x0",
    "maximumExtraDataSize": "0x20",
    "tieBreakingGas": false,
    "minGasLimit": "0x1388",
    "maxGasLimit": "7fffffffffffffffffffff",
    "minimumDifficulty":"0x14",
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
    "gasLimit": "0x7ffffffffffffffffffff",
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
        "genesisVarlitor": [
        ]
    },
    "00000000000000000000000000000000766f7465":{
        "currency":{
                "cookies": "0",
                "fcookie": "2900000000000000",
                "brc": "2900000000000000"
        }
    },
    "042610e447c94ff0824b7aa89fab123930edc805":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "580000000000000000000"
        }
    },
    "e523e7c59a0725afd08bc9751c89eed6f8e16dec":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "580000000000000000000"
        }
    },
    "6e8c3d142894db1e06a026497f6b506c49069908":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "580000000000000000000"
        }
    }
}
}

```
config.json
```json
{
  "private_key":[
    "3AkfCdQgj3cac7JfXfs16gTNGcUgz8HXFJxedjXdDnxM",
    "684Yp98vAVcn5wG4tSmwxrVpAkKxkv81MPeuyvWiuYdx",
    "8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve",
    "DTzq6DsXGiQMVvRsXAXr3CvCxNaQaqZQBUHgPMsXPiiD"
  ],
  "peer_host":[
    {
        "node_id":"9fb8c2fb7441cae64a2e23e2590e79c931d7b32c647fa4c13d76a3362442d5607854d17e19d900b3cb3a3f50a79ea3119846e7569131cb415b14c6b7d2c3ba1a",
        "host":"10.0.0.41:37400"
    }
  ]
}
```
#### Attachment: Description of the genesis.json field  
```
"sealEngine"           : Consensus algorithm   
"accountStartNonce"    : Account start nonce value  
"networkID"            : network id  
"chainID"              : chain id  
"maximumExtraDataSize" : Maximum number of bytes of additional data  
"tieBreakingGas"       : by default false, 
"minGasLimit"          : Minimum transaction cost in the block  
"maxGasLimit"          : Maximum transaction cost in the block  
"minimumDifficulty"    : Minimum block difficulty 
"dposEpochInterval"    : Block cycle duration event 0: indicates permanent  
"dposVarlitorInterval" : create a block node use time  
"dposBlockInterval"    : Out of a block for the longest time  
"genesis"              : Indicates information inside the creation block  
"nonce"                : Random number, corresponding to the creation block Nonce field  
"difficulty"           : The difficulty factor corresponds to the Difficulty field of the creation block. When building a private chain, you need to choose the appropriate difficulty value according to the situation, in order to adjust the block.  
"mixHash"              : A hash value corresponding to the Mix Digest field of the creation block. Together with the nonce value, it has been proved that enough calculations have been made on the block.  
"author"               : An address, the address of the creator of the creation block  
"timestamp"            : UTC timestamp, corresponding to the creation zone block Time field  
"parentHash"           : a hash, the hash of the parent node of the creation block  
"extraData"            : Additional data, corresponding to the creation block Extra field  
"gasLimit"             : Fuel cap, corresponding to the creation zone block GasLimit field  
"sign"                 : Signature, the creation block is 130-bit 0  
"accounts"             : 000000000067656e657369735661726c69746f72 The genesisVarlitor under this address is the address for the block
                         The genesisVarlitor under the address 0000000067656e6573697343616e646964617465 is the address for the spare block

"currency"             : set currency.(brc:Chain currency，cookies：Fuel coin，fcookie：Frozen fuel coin)