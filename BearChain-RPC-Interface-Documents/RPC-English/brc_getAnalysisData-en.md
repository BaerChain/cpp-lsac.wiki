### brc_getAnalysisData : Parsing serialized data
* require
```
'{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294e79fead329b69540142fabd881099c04424cc49f94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294e79fead329b69540142fabd881099c04424cc49f94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}'
```

* example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294e79fead329b69540142fabd881099c04424cc49f94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294e79fead329b69540142fabd881099c04424cc49f94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}' http://10.0.0.41:18545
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
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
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
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"to": "0x042610e447c94ff0824b7aa89fab123930edc805",
		"transcation_numbers": "0x10000",
		"transcation_type": "0x2",
		"type": "0x2"
	}, {
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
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
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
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
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"to": "0xe79fead329b69540142fabd881099c04424cc49f",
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