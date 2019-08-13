### brc_inspectTransaction : Analyzing Transaction Data
* request
```
'{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8968005831388009400000000000000000000000000000000766f746580b6f5b4f30294e79fead329b69540142fabd881099c04424cc49f94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a00026a025558263644754242d8488873590512926b53039c8f10676a5454cf38558c783a0772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea"],"id":17}'
```

* example
```
curl -d '{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8968005831388009400000000000000000000000000000000766f746580b6f5b4f30294e79fead329b69540142fabd881099c04424cc49f94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a00026a025558263644754242d8488873590512926b53039c8f10676a5454cf38558c783a0772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea"],"id":17}' http://10.0.0.41:18545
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
		"data": "0xf5b4f30294e79fead329b69540142fabd881099c04424cc49f94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a000",
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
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