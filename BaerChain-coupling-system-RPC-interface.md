## BaerChain coupling system RPC interface

### Get orders that exist in the trading pool
*	request

`{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["1", "0", "10"],"id":1}`

*	Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["buy", "BRC", "10"],"id":1}' http://10.0.0.41:18545
```

* Parameter description
```
Method: [required] method name, such as brc_getPendingOrderPool
Params: [required] parameter list, array structure
        > array subscript 0: buy or sell type 
        > array subscript 1: currency type, BEC and FUEL
        > array subscript 2: amount of data, default is 10
```
* return results
```json
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"Address": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"Hash": "0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1",
		"price": "2",
		"token_amount": "2",
		"source_amount": "1",
		"create_time": "0x16a3a263a71",
		"order_type": "buy",
		"order_token_type": "FUEL",
		"order_buy_type": "only_price"
	}, {
		"Address": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"Hash": "0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1",
		"price": "2",
		"token_amount": "2",
		"source_amount": "1",
		"create_time": "0x16a3a263a71",
		"order_type": "buy",
		"order_token_type": "FUEL",
		"order_buy_type": "only_price"
	}]
}
```
* return parameter description
```
result           : json-object array,transaction array
address          : The address to submit a trade order
hash             : a Hash that waits for a matching transaction
price            : the unit price
token_amount     : Monetary amount
source_amount    : number of trades made
create_time      : the timestamp that waits for the matchmaking transaction to be initiated
order_type       : buy means buy, sell means sell
order_token_type : the currency type, FUEL and BRC two types
```














