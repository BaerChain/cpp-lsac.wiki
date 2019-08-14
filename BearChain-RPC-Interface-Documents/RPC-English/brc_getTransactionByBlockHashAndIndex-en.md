### brc_getTransactionByBlockHashAndIndex : Query transaction information based on specified block hash and index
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

