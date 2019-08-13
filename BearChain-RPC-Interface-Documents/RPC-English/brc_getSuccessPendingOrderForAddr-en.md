## BaerChain coupling system RPC interface
### brc_getSuccessPendingOrderForAddr : Get transaction whose specified address has been pinched successfully 
* request
```
{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrderForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "1562312503000", "1562312603000", "30", "latest"],"id":1}
```
* Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrderForAddr","params":["0x41ff923c81d7a47f262f9fca7359014cdc19c7f7", "1562312503000", "1562312603000", "30", "latest"],"id":1}' http://10.0.0.41:18545
```
* parameter description
```
method : method name, as brc_getSuccessPendingOrder
params : array structure, parameter list
         > Array index 0 : The address to query
         > array index 1 : Time to start the query(Need to be decima)
         > Array index 2 : The world of ending queries (must be longer than the time of starting queries, need to be decima)
         > Array index 3 : Number of successfully matched transactions queried (Max. 50)
         > array index 4 : block height,(passable value: latest, earliest, pending), default passes: latest,represents the latest block
```
* results

```json
{
	"id":1,
	"jsonrpc":"2.0",
	"result":[{
		"Acceptor":"0x41ff923c81d7a47f262f9fca7359014cdc19c7f7",
		"AcceptorHash":"0x6e7cf0151803927f2b9f0934b2f6a667cf87b7c23d7a86317ccd6fe165b9097c",
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x6ec92e0214b0d1b8517dc909c737da0c73bc8fbb19df3accd2b71d96a1696daf",
		"amount":"1000000000",
		"create_time":"0x16bc114eed8",
		"order_buy_type":"only_price",
		"order_token_type":"FUEL",
		"order_type":"sell",
		"price":"100000000"
	}]
}
```
* parameter description
```
result           : json-object array
Acceptor         : an address where a deal is accepted
Address          : Address to initiate the matching of pending orders
AcceptorHash     : a hash of a transaction whose address is matched
Hash             : a Hash that initiates a dealmaking address
Amount           : the number of tokens(8-bit precision)
create_time      : the timestamp from which a match is made
order_buy_type   : limited price(only_price),  market price(all_price)
order_token_type : the currency type, FUEL(Cookie)
order_type       : "buy" means buy, "sell" means sell
price            : the unit price(8-bit precision)
```

