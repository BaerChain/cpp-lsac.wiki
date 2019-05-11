## Get account information
#### request：
```
{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params：["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}
```

#### Example
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://10.0.0.41:18545
```

#### Submit parameters
| parameter name |  Required or not | Types of  | Example  | Description  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  yes | string  | "brc_getBalance"  | Method name  |
|  params | yes  |  array |  See the example below |  parameter list |

#### Param parameter Description
|Array subscript|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|yes|string|“0xffe917db507e44e0a050227708f6af7ecf21790c”|Account address|
|1|yes|string|"latest"|Get the latest account balance (by default this value)|

#### Return parameter
|  parameter name |  Required or not | Types of  | Example  | Description  |
|------------|------------|------------|------------|------------|
|Address|yes|string|"0x042610e447c94ff0824b7aa89fab123930edc805"|Query account address|
|BRC|yes|string|"0x3e8"|Check the number of coins owned by the account address (in hexadecimal display)|
|FBRC|yes|string|"0x0"|Check the number of coins whose account address is frozen (in hexadecimal display)|
|FBalance|yes|string|"0x0"|Check the number of fuel coins whose account address is frozen (in hexadecimal display)|
|balance|yes|string|"0x56bc75e2d63100000"|Check the number of fuel coins owned by the account address (in hexadecimal display)|
|ballot|yes|string|"0x0"|Check the number of votes that can be cast in the account address (in hexadecimal display)|
|poll|yes|string|"0x0"|If the account address is yes, the number of votes that other accounts will vote for in this account (in hexadecimal display)|
|nonce|yes|string|"0x0"|Record the number of times the sender of the transaction (hexadecimal display)|
|vote|yes|json'|null|Record the number of times the sender of the transaction (hexadecimal display)|
|BlockReward|no|json'|null|When the account is a block address, the fee received for each block is recorded.|

#### Return instance
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "Address": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "BRC": "0x3e8",
        "FBRC": "0x0",
        "FBalance": "0x0",
        "balance": "0x56bc75e2d63100000",
        "ballot": "0x0",
        "nonce": "0x0",
        "poll": "0x0",
        "vote": null
      }
}
```

## Get block height
#### request：
`{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}`

#### Example
`curl -d '{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}' http://10.0.0.41:18545`

#### Submit parameters
| parameter name |  Required or not | Types of  | Example  | Description  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  yes | string  | "brc_blockNumber"  | Method name  |
|  params | no|  array |  null |  parameter list |

#### Return parameter
|  parameter name |  Required or not | Types of  | Example  | Description  |
|------------|------------|------------|------------|------------|
|result|yes|string|"0x10e1"|Current block height (hexadecimal display)|

#### Return instance
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": "0x10e1"
}
```

## Get information about the specified block
#### request：
`{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["0x10e1",true],"id":17}`

#### Example
`curl -d '{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["0x10e1",true],"id":17}' http://10.0.0.41:18545`

#### Submit parameters
| parameter name |  Required or not | Types of  | Example  | Description  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  yes | string  | "brc_getBlockByNumber"  | Method name  |
|  params | yes|  array |  See the example below |  parameter list |

#### Param parameter Description
|Array subscript|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|yes|string|"0x10e1"|Block height|
|1|yes|bool|true|Returns whether the parameter contains transaction information|


#### Return parameter
|parameter name|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|author|yes|string|"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec"|Block address|
|extraData|yes|string|"0xd68094302e392e302b2b62663939444461727769417070"|extra information|
|gasLimit|yes|string|"0x100000000"|Block defined fuel limit|
|gasUsed|yes|string|"0x0"|The amount of fuel actually used by the block|
|hash|yes|string|"0xe19bcc1ee2dce1a93134b666a132ce4dbe00b59b315e9d81cdc093cae3428372"|The amount of fuel actually used by the block|
|logsBloom|yes|string|"0x000..."|logsBloom|
|miner|yes|string|"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec"|miner|
|number|yes|string|"0x10e1"|Block height|
|parentHash|yes|string|"0xc7beff390d8faf8d5e22954989f82e625a92846260ea61fbc9ebb9bda0207c29"|parentHash|
|receiptsRoot|yes|string|"0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421"|receiptsRoot|
|sha3Uncles|yes|string|"0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347"|sha3Uncles|
|sign|yes|string|"0x1c2558b..."|Block signature|
|size|yes|string|"0x4d"|Block size|
|stateRoot|yes|string|"0x52d021d..."|State hash|
|timestamp|yes|string|"0x16a9b2f990e"|Block timestamp|
|totalDifficulty|yes|string|"0x21c40000"|Total difficulty of the block|
|transactions|yes|json|[]|Block contains transactions|
|transactionsRoot|yes|string|0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421|Block transaction total hash|
|uncles|yes|json|[]|uncles|

#### Return instance
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "author": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "extraData": "0xd68094302e392e302b2b62663939444461727769417070",
        "gasLimit": "0x100000000",
        "gasUsed": "0x0",
        "hash": "0xe19bcc1ee2dce1a93134b666a132ce4dbe00b59b315e9d81cdc093cae3428372",
        "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "miner": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "number": "0x10e1",
        "parentHash": "0xc7beff390d8faf8d5e22954989f82e625a92846260ea61fbc9ebb9bda0207c29",
        "receiptsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
        "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
        "sign": "0x1c2558b10b1374da285b9324a06cde475e07e65f753c29dbb0fe9883b90125f439c3dd15c5a7d93c1cd4018dede2d9bc51ee5688168b39154af6677770a9ffe500",
        "size": "0x4d",
        "stateRoot": "0x52d021d3cbc6c19ab7d50e59ba8d3bb259ce83724781203f392589912d860ff5",
        "timestamp": "0x16a9b2f990e",
        "totalDifficulty": "0x21c40000",
        "transactions": [],
        "transactionsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
        "uncles": []
    }
}
```


## Query transaction by transaction hash
#### request：
```
{"jsonrpc":"2.0","method":"brc_getTransactionByHash","params":["0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"],"id":17}
```

#### Example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByHash","params":["0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"],"id":17}' http://10.0.0.41:18545
```

#### Submit parameters
| parameter name |  Required or not | Types of  | Example  | Description  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  yes | string  | "brc_getTransactionByHash"  | Method name  |
|  params | yes|  array |  See the example below |  parameter list |

#### Param parameter Description
|Array subscript|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|yes|string|"0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"|Transaction hash|

#### Return parameter
|parameter name|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|blockHash|yes|string|"0xaa9a02874f43068df8bb38172431c602c4a40bd33ba688ecf24319088215c6db"|blockHash|
|blockNumber|yes|string|"0x5"|Block height|
|from|yes|string|"0x042610e447c94ff0824b7aa89fab123930edc805"|Transaction promoter|
|hash|yes|string|"0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"|Transaction hash|
|input|yes|string|"0xefaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b50101"|data Serialized value|
|nonce|yes|string|"0x0"|Number of transactions|
|to|yes|string|"0x00000000000000000000000000000000766f7465"|Transaction recipient|
|transactionIndex|yes|string|"0x0"|Transaction number in the block|


#### Return instance
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "blockHash": "0xaa9a02874f43068df8bb38172431c602c4a40bd33ba688ecf24319088215c6db",
        "blockNumber": "0x5",
        "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "gas": "0x13880",
        "gasPrice": "0x13880",
        "hash": "0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6",
        "input": "0xefaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b50101",
        "nonce": "0x0",
        "to": "0x00000000000000000000000000000000766f7465",
        "transactionIndex": "0x0",
        "value": "0x1388"
    }
}
```


## Deserialization transaction
#### request：
```
{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"],"id":1}
```

#### Example
```
curl -d '{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"],"id":1}' http://10.0.0.41:18545
```

#### Submit parameters
| parameter name |  Required or not | Types of  | Example  | Description  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  yes | string  | "brc_inspectTransaction"  | Method name  |
|  params | yes|  array |  See the example below |  parameter list |

#### Param parameter Description
|Array subscript|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|yes|string|"0xf895808301..."|Transactionalized data|

#### Return parameter
|parameter name|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|data|yes|string|"0xefaeed02940426..."|Data field serialized data|
|from|yes|string|"0x042610e447c94ff0824b7aa89fab123930edc805"|Transaction promoter|
|hash|yes|string|"0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"|Transaction hash|
|nonce|yes|string|"0x0"|Number of transactions|
|r|yes|string|"0xe3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040ada"|Transaction signature data|
|s|yes|string|"0x710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"|Transaction signature data|
|sighash|yes|string|"0x9a53fa00b03af83b727e1d42f2e3b23782d7354cf1aa3a4e218f215d29127df3"|Transaction signature data|
|v|yes|string|"0x1"|Transaction signature data|
|to|yes|string|"0x00000000000000000000000000000000766f7465"|Transaction recipient|


#### Return instance
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "data": "0xefaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b50101",
        "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "gas": "0x13880",
        "gasPrice": "0x13880",
        "hash": "0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6",
        "nonce": "0x0",
        "r": "0xe3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040ada",
        "s": "0x710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998",
        "sighash": "0x9a53fa00b03af83b727e1d42f2e3b23782d7354cf1aa3a4e218f215d29127df3",
        "to": "0x00000000000000000000000000000000766f7465",
        "v": "0x1",
        "value": "0x1388"
    }
}
```


## Transaction interface
#### request
```
{"jsonrpc":"2.0","method":"brc_sendRawTransaction","params":["0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"],"id":1}
```

#### Example
```
curl -d '{"jsonrpc":"2.0","method":"brc_sendRawTransaction","params":["0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"],"id":1}' http://10.0.0.41:18545
```

#### Submit parameters
| parameter name |  Required or not | Types of  | Example  | Description  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  yes| string  | "brc_sendRawTransaction"  | Method name|
|  params | yes|  array |  See the example below|  parameter list|

#### Param parameter Description
|Array subscript|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|是|string|"0xf895808301..."|Transactionalized data|

#### Return parameter
|parameter name|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|result|yes|string|"0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6..."|Return transaction hash|

#### Return instance
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"
}
```