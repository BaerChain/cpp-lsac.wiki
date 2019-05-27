### Get account information
* request：
```
{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params：["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}
```

* example
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://10.0.0.41:18545
```

* submit parameters
```
method : method name, such as brc_getBalance
params : array structure, parameter list
         > array index 0 : account address, such as: 0 xffe917db507e44e0a050227708f6af7ecf21790c
         > array index 1 : Get the latest account balance (default: latest)
```

* results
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
* parameter description
```
Address     : account Address, such as: 0 x042610e447c94ff0824b7aa89fab123930edc805
BRC         : number of linked COINS owned by the account address
FBRC        : number of blockchain COINS whose account address is frozen
FBalance    : the number of fuel COINS whose account address has been frozen
balance     : the number of fuel coinsowned by the account address
ballot      : number of votes in a ballot from an account address
poll        : if the address is a campaign address, it is the number of votes cast for that account by another account
nonce       : the number of times the transaction sender is recorded
vote        : record the number of times a transaction was sent
BlockReward : when this account is a block address, the amount of money paid per block is recorded
```

### Get the block height
* request
```
{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}
```

* example
```
curl -d '{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}' http://10.0.0.41:18545
```
* parameter description
```
method: method name, such as brc_blockNumber
params: parameter list, null by default
```

* results

```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": "0x10e1"
}
```
* parameter description
```
result: current block height
```

### Gets the information for the specified block
* request
```
{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["0x10e1",true],"id":17}
```

* example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["0x10e1",true],"id":17}' http://10.0.0.41:18545
```

* parameter description
```
method: method name, such as brc_getBlockByNumber
params: array structure, parameter list
        > array subscript 0: block height, as 0x10e1
        > array subscript 1: specifies whether the return parameter contains transaction information, default: true
```
* results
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
* parameter description
```
author: outgoing address
extraData: additional information
gasLimit: the upper limit of fuel defined by a block
gasUsed: the amount of fuel actually used in the block
hash             : hash value
logsBloom        : brown filter
miner            : miner's address
number           : block height
parentHash       : parent block hash
peceiptsRoot     : a receipt hash
sha3Uncles       : tertiary block hashing
sign             : block signature
size             : block size
stateRoot        : state hash
timestamp        : block timestamp
totalDifficulty  : totalDifficulty of block
transactions     : the block contains transactions
transactionsRoot : the total hash of a block transaction
uncles           : block tertiary block
```





