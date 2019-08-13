#### 1、Required configuration file：
* genesis.json  
* config.json 
> Description：

> (1) genesis.json  content some configuration of the chain

> (2) config.json  deploy the private key of your own outbound account

#### 2、start cmd：
* ./brcd --config ./genesis.json --accountJson ./config.json -d ./data --db-path ./db -v 2 --log-channels  warn error --listen 36575 --http_port 8119 -a d15c70cb560cea42995c9f52858778aa8b08c1c1 -m on

* Description：
```
required:
-d          : The path is the location where the chain information is saved.
--db-path   : Where the chain data is saved
--listen    : For the port of the chain data transmission, the following node connection is the port used
--http_port : For the port used by the rpc interface, send a command to the node through this port

Optional:
-v          : Log level after startup
-a   		: Address of Block Account
-m		  	: Start-up block.
```

#### 3、genesis.json and config.json
* genesis.json
```json
{
  "sealEngine":"SHDpos",
  "params": {
    "accountStartNonce": "0x00",
    "networkID": "0x0",
    "chainID": "0x1",
    "maximumExtraDataSize": "0x20",
    "tieBreakingGas": false,
    "minGasLimit": "0x1388",
    "maxGasLimit": "7fffffffffffffffffffff",
    "minimumDifficulty":"0x14",
    "dposEpochInterval": 0,
    "dposVarlitorInterval":1000,
    "dposBlockInterval": 1000
  },
  "genesis":{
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
            "4d51ba213bad0f7ed97d336b2c00dc76576aac98",
            "8870f2e94d485ae78e70269a730b34c30132d88d",
            "19472617f1b685dd89b05d4c9eadb742da966a3c",
            "687ec522068acf768a6d3d831c39fadb674b39da",
            "49d233b6815dc0970458036cd1b1f9b0aaeb1e4f",
            "239d5368178b761b4b2f167a908e9797620fb934",
            "adac92008f03107e11cec579b66a26b2b0f31686",
            "a105a2971e22df8678c1977e29ccc2b176acec9d",
            "bd0f16716a14a758b71386aee788aca8f5bbb263",
            "c815dc68af24de193269fef5901eaaf23919ccf1",
            "643dddd85490ab2027485db726f789b26ea15966",
            "b24219bfb32cc17cf85f0ee5cbead3d7907cd77d",
            "136383aeeaf7b061843c788d3b37b65ebb53fa6d",
            "35e90dff4f118e2bb724b046ce041fb0e1ccdd1e",
            "455081db530d645f6a9c8baffd1580e965216e81",
            "b7e8d387ea4783afa73fdbce7feb78636d827fe2",
            "a3e14e35079fe44267bdd94babbb50dc2a4fe448",
            "adc2ec205e626826ac2b3ccabf2c7595b1a2b941",
            "29ba89c1e7993542eb759a060749bf3269526ecd",
            "cd77a1540e2e93278a89e0ded3b027d7dd6935ef",
            "0c40635a7e0e12958d8ebd0e4e8dca846f48e293"
            ]
    },
    "0000000067656e6573697343616e646964617465":{
        "genesisVarlitor": [
            "42daa2ba4f1e521b0e36fc486aa67ff335071c11",
            "5be003232b41ae83e23801ef3794b30e5c19e27e",
            "910ab9bd72f1fc270e7793402936dcbd7aff604d",
            "cb2cb2608f63b123d8bd2ffe223ecaeff78d6ead",
            "783a36b30543ab1d372bc2e75785ddfaf0c6100e",
            "8f6b2ea48cdc75c7a242e3a9f28b6bd012e28d12",
            "ba1dde2d2ab18d671ac5978329306c64f1c9b9ce",
            "b55156b074f43358366cd35e37399518fc6e24ed",
            "f69db1cc9033f8b9aeae7475291f0aa38512109b",
            "5766268cde20efbb2e6749d098472c7a933cdc9e",
            "566c40c134f26c79e7237cdeac9e0b90a9b38f48",
            "a7f38b517edc7ad5fb0ead944c033d3862b48eea",
            "abd147e73176b1759a9e004f66ee24e46fc964f9",
            "a32d4138fe723c7107c2da315fd18c7f3d1ea20b",
            "997d7d94b715c37d599d6312dd5257fb652cd444",
            "b512b990a81d7d86131135688280e9a2a242a067",
            "db8afb72a65304e06862498f8b49650743965972",
            "9fd975135af939121e9a9261821e4a4cbd2565a1",
            "84bcca74c4bc1cb66cc57550fe2ee9d98f8da8c1",
            "1fe79dc07f1fb4be5e5c3a1cffd1cf3108ac0e35",
            "c36ebae8002b7ceeade7e20a17fffb8e062fe236",
            "c7c2b38460c41a89b885ac8d1a9dc4f4d9fddf2f",
            "913af8f6e9f60b2bce219c4719d9cc3320b9d564",
            "325914895aeacf420dc7774c9f29e2430f3e0c79",
            "ee3d85bc5dfc24968d845bbc7106b38029f53495",
            "1195b47186cd5da8423a32d802bdfd0a430dd7ff",
            "81e69e5f8a084d68c502a6cbb80441d546c1ed14",
            "e7733d4288baf97848b05ff5be7016fa5ec24c57",
            "97223efabcd242c1e720f749f3148bd0f9274d1c",
            "42f5407a82359fb15125cff542c0ec2f4baacb1f"
        ]
    },
    "000000000000000000000042616572436861696e":{
        "currency":{
                "cookies": "0",
                "fcookie": "2900000000000000"
        }
    },
    "e79fead329b69540142fabd881099c04424cc49f":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "2900000000000000"
        }
    },
    "db1874c67cf3628690c795f0553e0e2904b02ffd":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "2900000000000000"
        }
    },
    "c3eb4d16a99e0a04de3242729a759a45809d2628":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "2900000000000000"
        }
    }
}
}

```
* config.json
```json
{
  "private_key":[
  ],
  "peer_host":[
        {
            "node_id":"25229b4f578bd8c78a5b6da8db10d432c2c8da012a63167bae6b16fdc0fa526e2c87ca39b0efb54dd15fe177e3cb1a0dc41021aa965105bab54d2743d67b0dd0",
            "host":"47.74.235.122:32002"
        },
        {
            "node_id":"503c5483c7f3d46aa8c533549e0e3c487f8ff99d5f5fe8671633f247748a14e0e26a95799ecf83d0fcfd5b23e32465e5dc385f4a4eec98643f4f9b448bcd7beb",
            "host":"47.88.224.2:32002"
        },
        {
            "node_id":"369663d51facf80a6412f6d8a98c86308d114a62f8b3b23b16dbad50830d0a3e3cadd3008e698f9dd2fee2f82b6c49f716c18cbce21864d3d48b48afdf45145e",
            "host":"47.75.202.54:32002"
        },
        {
            "node_id":"0b600670e6c67971d172d465629e1c4cb4deadd4752e96b6b7b280898411fbe7a9832b1edf50d6942c71ed25cf67310c5a9a7057595a122f8ccc57222bb0a6be",
            "host":"47.254.235.52:32002"
        },
        {
            "node_id":"52963ce0ffb095e883662f8916a0f5e2a18693093d2c9458244e832ca912a043c99bc51f4e24e3c28f325652675d6f87b8caa16d538a2fa043f4aaca6cb1aeea",
            "host":"47.89.185.62:32002"
        },
        {
            "node_id":"525c117a7bb20bd5cd173024a88bf2a0abbb117b6ba423a4455ff74f36a4a075c99b5db46b36c237ba1856a863a59aab322485f702cf9d9874ec3d9d04e3a405",
            "host":"47.90.211.41:32002"
        },
        {
            "node_id":"a3f7b3431985556ab06ee1c51537957480f714fc210958cbae207d89bda7d42461d36b2e55667f1b28479bcd812761aab42e194c29d87dedf7d9aabbd670e5dc",
            "host":"47.90.251.107:32002"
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
```
#### remarks
```
genesis.json file has the highest priority, such as: even if the chainID is set in the code, the chainID of the genesis.json file configuration is still prevailing
```