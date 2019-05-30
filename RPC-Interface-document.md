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
{
    "jsonrpc":"2.0",
    "method":"brc_blockNumber",
    "params":[],"id":17}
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
{
    "jsonrpc":"2.0",
    "method":"brc_getBlockByNumber",
    "params":[
        "0x10e1",
        true
    ],
    "id":17
}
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
author           : outgoing address
extraData        : additional information
gasLimit         : the upper limit of fuel defined by a block
gasUsed          : the amount of fuel actually used in the block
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

### Query the transaction information through the transaction hash
* request
```
{
    "jsonrpc":"2.0",
    "method":"brc_getTransactionByHash",
    "params":["0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"],
    "id":17
}
```

* example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByHash","params":["0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"],"id":17}' http://10.0.0.41:18545
```

* parameter description
```
method : method name, such as brc_getTransactionByHash
params : array structure, parameter list
        > array index 0: transaction hash, which defaults to a single argument
```

* results
```json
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

* parameter description
```
blockHash        : block hash
blockNumber      : block height
from             : the deal promoter
hash             : transaction hash
input            : the serialized value
nonce            : number of transactions recorded
to               : the recipient of the transaction
transactionIndex : the transaction sequence number in the block
```
### deserialize the transaction
* request
```
{
    "jsonrpc":"2.0",
    "method":"brc_inspectTransaction",
    "params":[
        "0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"
    ],
    "id":1
}
```

* instruction example
```
curl -d '{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"],"id":1}' http://10.0.0.41:18545
```

* parameter description
```
method : name of method, such as brc_inspectTransaction
params : array structure, parameter list, default 1 element
         > array index 0: the serialized data of the transaction
```

* results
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
* parameter description
```
data    : data field, serialized data
from    : the address of the transaction promoter
hash    : transaction hash
nonce   : number of transactions recorded
r       : transaction signature data
s       : transaction signature data
sighash : trading signature data
v       : transaction signature data
to      : the address of the transaction receiver
```

### transaction interface
* request
```
{
    "jsonrpc":"2.0",
    "method":"brc_sendRawTransaction",
    "params":[
        "0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"
    ],
    "id":1
}
```

* example
```
curl -d '{"jsonrpc":"2.0","method":"brc_sendRawTransaction","params":["0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"],"id":1}' http://10.0.0.41:18545
```

* parameter description
```
method : method description, such as "brc_sendRawTransaction"
params : array structure, parameter list, default is 1 element
        > array index 0, the serialized data of the transaction
```

* results
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"
}
```

* parameter description
```
result: the transaction hash returned
```

### Get transaction credentials
* request
```
{
    "jsonrpc":"2.0",
    "method":"brc_getTransactionReceipt",
    "params":[
        "0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"
    ],
    "id":1
}
```

* example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"],"id":1}' http://10.0.0.41:18545
```
* parameter description
```
method : method name, such as brc_getTransactionReceipt
params : array structure, parameter list, default is 1 element
         > array index 0: transaction hash
```
* results
```json
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"blockHash": "0xf65ad7f07d991a93ffd3e7f6d45fab3c0f6022b55c7dd53b5c615477ccbc88eb",
		"blockNumber": 1159,
		"contractAddress": "0xbb211c682d917ebf0383e8a3c2e6b4de148a645f",
		"cumulativeGasUsed": "0x5208",
		"from": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"gasUsed": "0x5208",
		"logs": [],
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"stateRoot": "0xa34fc2b8e86f5ae37d66c3cc775fe9fe0891a8a557c4d92dc32f7f20f3e0e131",
                "status": "1",
		"to": "0xffff19f5ada6a28821ce0ed74c605c8c086ceb35",
		"transactionHash": "0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954",
		"transactionIndex": 0
	}
}
```
* parameter description
```
blockHash        : the hash in the block on the exchange
blockNumber      : the blockNumber in the exchange
contractAddress  : the contractAddress when the contract is deployed; Otherwise, it is a random value
from             : transaction sender address
logs             : an array of the log objects generated by the transaction
logsBloom        : bloom filter, lightweight client for fast extraction of related logs
stateRoot        : transaction status root
status           : Transaction status 1 indicates success and 0 indicates failure
to               : the transaction receiver address, which is null for the contract creation transaction
transactionHash  : transactionHash
transactionIndex : the index number of a transaction within a block
```









