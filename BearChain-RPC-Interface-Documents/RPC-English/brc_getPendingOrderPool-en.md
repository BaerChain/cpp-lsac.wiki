## BaerChain coupling system RPC interface
### brc_getPendingOrderPool : Get orders that exist in the trading pool
*	request

```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["sell", "BRC", "10","latest"],"id":1}
```

*	Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["sell", "BRC", "10","latest"],"id":1}' http://10.0.0.41:18545
```

* Parameter description
```
Method: [required] method name, such as brc_getPendingOrderPool
Params: [required] parameter list, array structure
        > array index 0 : buy or sell type 
        > array index 1 : currency type：FUEL(in this case, "buy")
        > array index 2 : amount of data, default is 10(in this case, "FUEL")
		> array index 3 : block hegiht (passable value: latest, earliest, pending), default passes: latest,represents the latest block
```
* results
```json
{
"id":1,
"jsonrpc":"2.0",
"result":[{
	"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
	"Hash":"0xe8e0b418bc0c5c999accbf63849ac40b10f5aced8cee8bc3a86c8d5174327c1e",
	"create_time":"0x16afe84eb48",
	"order_token_type":"FUEL",
	"order_type":"sell",
	"price":"200000000",
	"source_amount":"100000000000",
	"token_amount":"100000000000"},
     {
	"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
	"Hash":"0xe8e0b418bc0c5c999accbf63849ac40b10f5aced8cee8bc3a86c8d5174327c1e",
	"create_time":"0x16afe84eb48",
	"order_token_type":"FUEL",
	"order_type":"sell",
	"price":"200000000",
	"source_amount":"100000000000",
	"token_amount":"100000000000"
}]
}
```
* parameter description
```
result           : json-object array,transaction array
Address          : The address to submit a trade order
Hash             : a Hash that waits for a matching transaction
create_time      : the timestamp from which the transaction was initiated
order_token_type : the currency type, FUEL(Cookie)
order_type       : "buy" means buy, "sell" means sell
price            : the unit price(8-bit precision, such as: unit price is 2, then enter 200000000)
source_amount    : total number of hangs(8-bit precision, such as: Sell 2 cookies, it is 200000000)
token_amount     : the number of outstanding transactions(8-bit precision, such as: the number of unfilled is 1.8, it is 180000000)
```