## BaerChain coupling system RPC interface
### brc_getSuccessPendingOrder : Get the matching transaction that has succeeded
* request
```
{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "latest"],"id":1}
```
* Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "latest"],"id":1}' http://10.0.0.41:18545
```
* parameter description
```
method : method name, as brc_getSuccessPendingOrder
params : array structure, parameter list
         > Array index 0 : volume, default is 100
         > array index 1 : block height,(passable value: latest, earliest, pending), default passes: latest,represents the latest block
```
* results

```json
{
	"id":1,
	"jsonrpc":"2.0",
	"result":[{
		"Acceptor":"0x00000000000000000000000000000000766f7465",
		"AcceptorHash":"0x0000000000000000000000000000000000000000000000000000000000000001",
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x97098f7b39cfda4c97b1d2feac29d6a338ab712760c9dca5e55fea889ab14156",
		"amount":"1000000000",
		"create_time":"0x16af74b89e0",
		"order_buy_type":"only_price",
		"order_token_type":"FUEL",
		"order_type":"buy",
		"price":"100000000"},
           {
		"Acceptor":"0x00000000000000000000000000000000766f7465",
		"AcceptorHash":"0x0000000000000000000000000000000000000000000000000000000000000001",
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x97098f7b39cfda4c97b1d2feac29d6a338ab712760c9dca5e55fea889ab14156",
		"amount":"10",
		"create_time":"0x16af74b89e0",
		"order_buy_type":"only_price",
		"order_token_type":"FUEL",
		"order_type":"buy",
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

