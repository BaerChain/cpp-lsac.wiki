### brc_getTransactionByHash : Search for transaction information through transaction hash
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