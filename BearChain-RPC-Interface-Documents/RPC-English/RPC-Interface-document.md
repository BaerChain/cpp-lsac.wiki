## Submit a transaction
#### request：
```
{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}
```
### Note: You must unlock the transfer account before all transactions.

#### Example
```
curl -d '{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}' http://10.0.0.41:18545
```
####  Parameter specification
```
"method" : [required] method name, such as : brc_sendRawTransaction
"params" : [required] parameter list, such as:①
```
* ①Raw value of signature transaction,string type, as follows:
```
"0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"
```
#### Returns example
```json
{
    "id": 12,
    "jsonrpc": "2.0",
    "result": "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3"
}
```
#### Returns a parameter description
```
"result" : "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3" transaction hash
```




### Analyzing Transaction Data
* request
```
'{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8968005831388009400000000000000000000000000000000766f746580b6f5b4f30294cccc7a30bf688c060524dfd759fe2627ed3387bc94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a00026a025558263644754242d8488873590512926b53039c8f10676a5454cf38558c783a0772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea"],"id":17}'
```

* example
```
curl -d '{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8968005831388009400000000000000000000000000000000766f746580b6f5b4f30294cccc7a30bf688c060524dfd759fe2627ed3387bc94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a00026a025558263644754242d8488873590512926b53039c8f10676a5454cf38558c783a0772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea"],"id":17}' http://10.0.0.41:18545
```

* parameter description
```
method : Method name
params : Parameters, the transaction data that needs to be parsed
```

* 返回结果
```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"data": "0xf5b4f30294cccc7a30bf688c060524dfd759fe2627ed3387bc94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a000",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"gas": "0x138800",
		"gasPrice": "0x5",
		"hash": "0x38c6313ce4bcb60e6b94f88f49ca3eae06ba4d265e9c5c396d43c8fbbbc26389",
		"nonce": "0x0",
		"r": "0x25558263644754242d8488873590512926b53039c8f10676a5454cf38558c783",
		"s": "0x772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea",
		"sighash": "0x7fe50e82c5281726f424851a4645e7b8dcce076a81f68df34ee45509e4405d09",
		"to": "0x00000000000000000000000000000000766f7465",
		"v": "0x1",
		"value": "0x0"
	}
}
```
* 参数说明
```
data 		: Serialized data
from 		: Transaction initiation address
gas  		: Gas number
gasPrice 	: Unit price
hash 		: Transaction hash
nonce 		: Number of transactions initiated by a transaction initiator, one transaction at a time nonce+1
r 		: Transaction signature
s 		: Transaction signature
v 		: Transaction signature
to 		: Fixed address
sighash 	: Signature hash
value 		: Numerical value
```





### Parsing serialized data
* require
```
'{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}'
```

* example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}' http://10.0.0.41:18545
```

* parameter description
```
method : Method name
params : Parameters, that is, serialized data to be parsed, must be serialized data for several identified custom transactions such as: 1. vote; 2. brcTranscation; 3. pending order; 4. cancelPending Order and receivingincome, and the rest are considered invalid data.
```
#### Return to the results, the following provide several examples, specific return to the actual prevailing

* Return result 1: if a single brcTranscation transfer transaction
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0xd0e89b32875f5a1d68ecbfb3995263adc3439bea",
		"transcation_numbers": "0x3b9aca00",
		"transcation_type": "0x2",
		"type": "0x2"
	}]
}
```
* Return result 2: If two brcTranscation transfers, more than one will be included.

```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0x042610e447c94ff0824b7aa89fab123930edc805",
		"transcation_numbers": "0x10000",
		"transcation_type": "0x2",
		"type": "0x2"
	}, {
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0xeee227766ba28fa6abc9ec8fea0c56188bbd54c5",
		"transcation_numbers": "0x10000",
		"transcation_type": "0x2",
		"type": "0x2"
	}]
}
```
* If it is pendingOrder transaction
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"buy_type": "0x1",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"num": "0x2710",
		"pendingorder_type": "0x1",
		"price": "0x2710",
		"token_type": "0x1",
		"type": "0x3"
	}]
}
```

* If it's a vote transaction
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"type": "0x1",
		"vote_numbers": "0xa",
		"vote_type": "0x1"
	}]
}
```


* If the incoming data is incorrect (including both deployment and execution contracts are not resolved), the following error is returned
```
{
	"error": {
		"code": 0,
		"data": null,
		"message": "Invalid data format!"
	},
	"id": 1,
	"jsonrpc": "2.0"
}
```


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
         > array index 1 : Block situation (passable value: latest, earliest, pending), default passes: latest,represents the latest block
```

* results 1
```
{
	"id": 9,
	"jsonrpc": "2.0",
	"result": {
		"Address": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"BRC": "0x95ed2e302a973e3ce0a1f00",
		"FBRC": "0x0",
		"FBalance": "0x0",
		"balance": "0x95ed2e302a973e3d9ef0024",
		"ballot": "0x0",
		"cookieinsummury": "0x0",
		"nonce": "0x3",
		"poll": "0x0",
		"vote": null
	}
}
```
* results 2
```
{
	"id": 22,
	"jsonrpc": "2.0",
	"result": {
		"Address": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"BRC": "0xa0ddd70e38900",
		"FBRC": "0x0",
		"FBalance": "0x0",
		"balance": "0xa4d88dd7129ac",
		"ballot": "0x1869e",
		"cookieinsummury": "0x681654",
		"nonce": "0x18",
		"poll": "0x1",
		"vote": [{
			"Address": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
			"vote_num": "0x1"
		}, {
			"Address": "0xdb1874c67cf3628690c795f0553e0e2904b02ffd",
			"vote_num": "0x2"
		}]
	}
}
```
* parameter description
```
Address     		: Account address, such as: 0 x042610e447c94ff0824b7aa89fab123930edc805
BRC         		: Number of linked COINS owned by the account address
FBRC        		: Number of blockchain COINS whose account address is frozen
FBalance    		: The number of fuel COINS whose account address has been frozen
balance     		: The number of fuel coinsowned by the account address
ballot      		: Number of votes in a ballot from an account address
cookieinsummury		: Block profit
poll        		: If the address is a campaign address, it is the number of votes cast for that account by another account
nonce       		: The number of times the transaction sender is recorded
vote        		: Voteing situation
			> For null to say no vote
			> Where data is available, which addresses are recorded for voting
				> Address	: record the address of the voted person
				> vote_num  : Number of votes recorded for the voter
```

### Get block height
* request
```
{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}
```
* Instruction example
```
curl -d '{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}' http://10.0.0.41:18545
```

* Parameter Description
```
method : Method name, such as：brc_blockNumber
params : List of parameters, default is empty
```
* Return result
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": "0x10e1"
}
```
* Parameter Description
```
result : Current block height
```

### Get information about the specified block
* request
```
{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["17", true],"id":1}
```

* Instruction example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["17", true],"id":1}' http://10.0.0.41:18545
```

* Parameter Description
```
method : Method name,such as：brc_getBlockByNumber
params : Array structure, parameter list
         > Array subscript 0：block height，such as：17
         > Array subscript 1：Specify whether the return parameter contains transaction information. The default is true
```

* Return result

```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"author": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"extraData": "0xd68094302e392e302b2b32313163524c696e7578474e55",
		"gasLimit": "0x100000000",
		"gasUsed": "0x5f98",
		"hash": "0xcfa5fedfd8195abb2f1556f240f49a0769925016677cabf9ed1bde6457993503",
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"miner": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"number": "0xbd",
		"parentHash": "0x30cc261ca32244bdaaa4b7ae4c918268c1b4fd72407fd92ce4948eb37a71f4fb",
		"receiptsRoot": "0x22c688cf462219b87d78ea5efeb8f7fe39a426b3ca35bfcfe489f3fa5f23f1d4",
		"sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
		"sign": "0x9cfe4a0ccc8542bf704597d5299f60dd27d69f002b508d2300cd90560b806248711b766ceb2cda237061b333edc763069d3e5d82c9a1ee2641257c00d0578f6401",
		"size": "0x4a",
		"stateRoot": "0xfae894e0477a92bd26c7e1b8bb75545b51e52e791d34dee7d7530d9c6419a2e8",
		"timestamp": "0x16c812f4718",
		"totalDifficulty": "0xed8",
		"transactions": [{
			"baseGas": "0x5f98",
			"blockHash": "0xcfa5fedfd8195abb2f1556f240f49a0769925016677cabf9ed1bde6457993503",
			"blockNumber": "0xbd",
			"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
			"gas": "0x138080",
			"gasPrice": "0x5",
			"hash": "0xdd550ae2b530f9388a2d552c9f6cf7a2ccbdb07eb4a0acb802347d4492c22ee9",
			"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
			"nonce": "0x2",
			"r": "0xa624b1abd0614cc73d7f8b223fa6dac5f2ff25b0df9c4cd901cc6d6c187b4137",
			"s": "0x445e4ec03aa41ad9a1693445b87fb29e99992bf082cede9de28baca5df6ef007",
			"to": "0x00000000000000000000000000000000766f7465",
			"transactionIndex": "0x0",
			"v": "0x1",
			"value": "0x0"
		}],
		"transactionsRoot": "0x0ec3678572758a83fa8437923e931e23dc3ef42f986dc265ecdbc56ee7681588",
		"uncles": []
	}
}

```



* Parameter Description

```
author           : Block address
extraData        : Extra information
gasLimit         : Block defined fuel limit
gasUsed          : The amount of fuel actually used by the block
hash             : Hash
logsBloom        : Brown filter
miner            : Miner address
number           : Block height
parentHash       : Parent block hash
receiptsRoot     : Receipt hash
sha3Uncles       : Uncle block hash
sign             : Block signature
size             : Block size
stateRoot        : State hash
timestamp        : Block timestamp
totalDifficulty  : Total difficulty of the block
transactions     : Block contains transactions
        > baseGas	: The fuel value actually consumed by this transaction
        > blockHash	: Block hash of the block in which this transaction is located
        > blockNum	: The block height of the block where this transaction is located
        > from		: Transaction promoter
        > gas		: This transaction is expected to give a given fuel value
        > gasPrice	: The actual fuel unit price of this transaction
        > hash		: The hash value of this transaction
	> input		: Serialized data for transactions or contracts
        > nonce		: The number of transactions initiated by the transaction initiator, each time a transaction is initiated nonce+1
        > v 		: Transaction signature
        > r 		: Transaction signature
        > s 		: Transaction signature
        > to 		: Fixed address
        > value 	: Numerical value
transactionsRoot 	: Block transaction total hash
uncles           	: Uncle block
```

### 通过交易哈希查询交易信息
* require
```
{"jsonrpc":"2.0","method":"brc_getTransactionByHash","params":["0xab45b5f8b7fc89bcd01dc7b84e90f14286ceafe169245034e0cf456dffee3fe1"],"id":17}
```

* example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByHash","params":["0xab45b5f8b7fc89bcd01dc7b84e90f14286ceafe169245034e0cf456dffee3fe1"],"id":17}' http://10.0.0.41:18545
```

* Parameter Description
```
method : Method name
params : Array structure, parameter list
         > Array subscript 0: transaction hash, with only one parameter by default

```

* results

```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5f98",
		"blockHash": "0x542e115ef0336eeaf3c3d5ea2d1909ff8b51dd33c6703c91507cab00b13426da",
		"blockNumber": "0x339",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"gas": "0x138080",
		"gasPrice": "0x5",
		"hash": "0x3c6d96f5fc5cb978e04684532ab9fbdea6e1a8d49f688be31d66f192520e2443",
		"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
		"nonce": "0xd",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"value": "0x0"
	}
}
```



* Parameter Description
```
baseGas          : Gas base quantity
blockHash        : Block hash
blockNumber      : Block height
from             : Transaction promoter
gas              : Gas number
gasPrice         : Unit price
hash             : Transaction hash
input		 : Serialized data of transactions
nonce            : Number of transactions
to               : Transaction recipient
transactionIndex : Transaction number in the block
```
### Blocking blocks by block hashing
* request
```
{"jsonrpc":"2.0","method":"brc_getBlockByHash","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",true],"id":17}
```

* Instruction example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockByHash","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",true],"id":17}' http://10.0.0.41:18545
```

* Parameter Description
```
method : Method name,such as：brc_getBlockByHash
params : Array structure, parameter list
         > Array subscript 0: block hash,such as：0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a
         > Array subscript 1: Specify whether the return parameter contains transaction information. The default is: true
```

* result
```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"author": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"extraData": "0xd68094302e392e302b2b32313163524c696e7578474e55",
		"gasLimit": "0x100000000",
		"gasUsed": "0x5f98",
		"hash": "0xc13c96ac7f6456cfc51a893db809b968b842be0a7f5cb1a6f099ec1a05c3afb1",
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"miner": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"number": "0xa",
		"parentHash": "0x02e17ab283e1533df680a748938b38a79f955f58682130ebdc02ed8f00a66c22",
		"receiptsRoot": "0x22c688cf462219b87d78ea5efeb8f7fe39a426b3ca35bfcfe489f3fa5f23f1d4",
		"sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
		"sign": "0xe535b3abd8ae1574ef4870587ca3cb6c29701659cdef214f5c51b385d55861ae7d45c8534485e6d49d93a8f0f857cd259a4f725b1eceb51de23f16b71201f25f00",
		"size": "0x48",
		"stateRoot": "0x4f9dd28259090b3946f9c94a39e6e1f04e46433b3b80943b5f752304d598b7b4",
		"timestamp": "0x16c811ee3c8",
		"totalDifficulty": "0xdc",
		"transactions": [{
			"baseGas": "0x5f98",
			"blockHash": "0xc13c96ac7f6456cfc51a893db809b968b842be0a7f5cb1a6f099ec1a05c3afb1",
			"blockNumber": "0xa",
			"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
			"gas": "0x138080",
			"gasPrice": "0x5",
			"hash": "0xfad645eb5c77dc8bed9ef51b88f8130b80b25c3884ab4f8b0f3afbb4770943cd",
			"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
			"nonce": "0x1",
			"r": "0xf11dcb619d626f5cc427a58a28835a88fb03505d33420e0c8e412fc30cba4890",
			"s": "0x503afee857237caf2cb7cd0da80c56a61725e5d6930ed91173f380c9062f8648",
			"to": "0x00000000000000000000000000000000766f7465",
			"transactionIndex": "0x0",
			"v": "0x1",
			"value": "0x0"
		}],
		"transactionsRoot": "0x3263f9005b856915f42427ded1ede61eca74eff8ffa7248c94553d91bce77c7b",
		"uncles": []
	}
}

```

* Parameter Description

```
author           : Block address
extraData        : Extra information
gasLimit         : Block defined fuel limit
gasUsed          : The amount of fuel actually used by the block
hash             : Hash
logsBloom        : Brown filter
miner            : Miner address
number           : Block height
parentHash       : Parent block hash
receiptsRoot     : Receipt hash
sha3Uncles       : Uncle block hash
sign             : Block signature
size             : Block size
stateRoot        : State hash
timestamp        : Block timestamp
totalDifficulty  : Total difficulty of the block
transactions     : Block contains transactions
        > baseGas	: The fuel value actually consumed by this transaction
        > blockHash	: Block hash of the block in which this transaction is located
        > blockNum	: The block height of the block where this transaction is located
        > from		: Transaction promoter
        > gas		: This transaction is expected to give a given fuel value
        > gasPrice	: The actual fuel unit price of this transaction
        > hash		: The hash value of this transaction
	> input		: Serialized data for transactions or contracts
        > nonce		: The number of transactions initiated by the transaction initiator, each time a transaction is initiated nonce+1
        > v 		: Transaction signature
        > r 		: Transaction signature
        > s 		: Transaction signature
        > to 		: Fixed address
        > value 	: Numerical value
transactionsRoot : Block transaction total hash
uncles           : Uncle block
```

### Query transaction information based on specified block height and index
* request
```
{"jsonrpc":"2.0","method":"brc_getTransactionByBlockNumberAndIndex","params":["947","0"],"id":17}

```

* Instruction example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockNumberAndIndex","params":["947","0"],"id":17}' http://10.0.0.41:18545
```

* Parameter Description
```
method : Method name
params : Array structure, parameter list
         > Array subscript 0: block height
         > Array subscript 1: Transaction Number in Designated Block
```

* Return result
```json
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5f98",
		"blockHash": "0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7",
		"blockNumber": "0x11d",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"gas": "0x138080",
		"gasPrice": "0x5",
		"hash": "0x43439f12c70fcd32e5a4e8d76429a105308ba8ced9b10b7acfea266361278539",
		"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
		"nonce": "0x3",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"value": "0x0"
	}
}
```

* Parameter Description
```
baseGas		 : Base gas
blockHash        : Block hash
blockNumber      : Block height
from             : Transaction promoter
gas		 : Gas number
gasPrice	 : Unit price
hash             : Transaction hash
input		 : Serialized data for transactions or contracts
nonce            : Number of transactions
to               : Fixed address
transactionIndex : Transaction number in the block
value		 : Numerical value 
```

### Query transaction information based on specified block hash and index
* request
```
'{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7","0"],"id":17}'

```

* Instruction example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7","0"],"id":17}' http://10.0.5.40:8111
```

* Parameter Description
```
method : Method name
params : Array structure, parameter list
         > Array subscript 0: block height
         > Array subscript 1: Transaction Number in Designated Block
```

* Return result
```json
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5f98",
		"blockHash": "0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7",
		"blockNumber": "0x11d",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"gas": "0x138080",
		"gasPrice": "0x5",
		"hash": "0x43439f12c70fcd32e5a4e8d76429a105308ba8ced9b10b7acfea266361278539",
		"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
		"nonce": "0x3",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"value": "0x0"
	}
}
```

* Parameter Description
```
baseGas		 : Base gas
blockHash        : Block hash
blockNumber      : Block height
from             : Transaction promoter
gas		 : Gas number
gasPrice	 : Unit price
hash             : Transaction hash
input		 : Serialized data for transactions or contracts
nonce            : Number of transactions
to               : Fixed address
transactionIndex : Transaction number in the block
value		 : Numerical value 
```

### Get transaction credentials
* request
```
{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"],"id":1}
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
blockHash        : The hash in the block on the exchange
blockNumber      : The blockNumber in the exchange
contractAddress  : The contractAddress when the contract is deployed; Otherwise, it is a random value
from             : Transaction sender address
logs             : An array of the log objects generated by the transaction
logsBloom        : Bloom filter, lightweight client for fast extraction of related logs
stateRoot        : Transaction status root
status           : Transaction status 1 indicates success and 0 indicates failure
to               : The transaction receiver address, which is null for the contract creation transaction
transactionHash  : TransactionHash
transactionIndex : The index number of a transaction within a block
```

### Get the chain ID
* request
```
{"jsonrpc":"2.0","id":20,"method":"brc_chainId","params":[]}
```

* example
```
curl -d '{"jsonrpc":"2.0","id":20,"method":"brc_chainId","params":[]}' http://10.0.0.41:18545
```
* parameter description
```
method : method name, such as:brc_chainId
params : Array structure, empty by default
```

* results
```json
{
	"id": 20,
	"jsonrpc": "2.0",
	"result": "0x23"
}
```
* parameter description
```
result : Represented chain ID, hexadecimal

```

### Query all candidates and their corresponding votes
* request
```
{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}
```
* example
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://10.0.0.41:18545
```

* parameter description
```
method : method name, such as:brc_getVoted
params : Array structure, parameter list 
         > Array subscript 0: account address
         > Array subscript 1: Block situation (passable value: latest, earliest, pending), default passes: latest,represents the latest block
```

* results
```json
{
  "id": 9,
  "jsonrpc": "2.0",
  "result": {
    "total_voted_num": "0x2",
    "vote": [{
      "address": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
      "voted_num": "0x2"
    }]
  }
}
```
* parameter description
```
result          : json-object array, number of tickets corresponding to address
total_voted_num : total votes cast
vote            : voting array, which address voting information is displayed to
                  > address   : the address of the vote
                  > voted_num : number of votes cast
```










