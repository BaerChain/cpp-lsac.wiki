## BaerChain coupling system RPC interface

### Get orders that exist in the trading pool
*	request

```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["sell", "BRC", "10","-1"],"id":1}
```

*	Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["sell", "BRC", "10","-1"],"id":1}' http://10.0.0.41:18545
```

* Parameter description
```
Method: [required] method name, such as brc_getPendingOrderPool
Params: [required] parameter list, array structure
        > array index 0 : buy or sell type 
        > array index 1 : currency type, BEC and FUEL(in this case, "buy")
        > array index 2 : amount of data, default is 10(in this case, "BRC")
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
	"order_token_type":"BRC",
	"order_type":"sell",
	"price":"2",
	"source_amount":"1000",
	"token_amount":"1000"},
     {
	"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
	"Hash":"0xe8e0b418bc0c5c999accbf63849ac40b10f5aced8cee8bc3a86c8d5174327c1e",
	"create_time":"0x16afe84eb48",
	"order_token_type":"BRC",
	"order_type":"sell",
	"price":"2",
	"source_amount":"1000",
	"token_amount":"1000"
}]
}
```
* parameter description
```
result           : json-object array,transaction array
Address          : The address to submit a trade order
Hash             : a Hash that waits for a matching transaction
create_time      : the timestamp from which the transaction was initiated
order_token_type : the currency type, FUEL and BRC two types
order_type       : "buy" means buy, "sell" means sell
price            : the unit price
source_amount    : total number of hangs
token_amount     : the number of outstanding transactions
```
### Gets the matching transaction at the specified address
* request:
```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec", "10", "-1"],"id":1}
```
* Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec", "10", "-1"],"id":1}' http://10.0.0.41:18545
```
* Parameter description
```
method : [required], the method name, such as: brc_getPendingOrderPoolForAddr
params : [required], parameter list, array structure
         > array index 0 : Originator address, such as: 0 xffe917db507e44e0a050227708f6af7ecf21790c
         > array index 1 : data size, default is 10
         > array index 2 : block height -1 represents the latest
```
* results
```json
{
	"id":1,
	"jsonrpc":"2.0",
	"result":[{
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x6f4d0684e25cb76930ae5965b627e56b0c4a030231b83a7f6b1b8e21e48e5819",
		"create_time":"0x16afe6f1d40",
		"order_token_type":"BRC",
		"order_type":"sell",
		"price":"1",
		"source_amount":"100",
		"token_amount":"100"},
           {
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x6f4d0684e25cb76930ae5965b627e56b0c4a030231b83a7f6b1b8e21e48e5819",
		"create_time":"0x16afe6f1d40",
		"order_token_type":"BRC",
		"order_type":"sell",
		"price":"1",
		"source_amount":"100",
		"token_amount":"100"
}]
}
```
* parameter description
```
result           : json-object array, transaction array
Address          : Address are cancelled, such as: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec
Hash             : waiting for broker trading Hash
create_time      : the timestamp from which the transaction was initiated
order_token_type : the currency type, FUEL and BRC two types
order_type       : "buy" means buy, "sell" means sell
price            : the unit price
source_amount    : total number of hangs
token_amount     : the number of outstanding transactions
```
### Get the matching transaction that has succeeded
* request
```
{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "-1"],"id":1}
```
* Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "-1"],"id":1}' http://10.0.0.41:18545
```
* parameter description
```
method : method name, as brc_getSuccessPendingOrder
params : array structure, parameter list
         > Array index 0 : volume, default is 100
         > array index 1 : block height,-1 is the latest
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
		"amount":"10",
		"create_time":"0x16af74b89e0",
		"order_buy_type":"only_price",
		"order_token_type":"BRC",
		"order_type":"buy",
		"price":"1"},
           {
		"Acceptor":"0x00000000000000000000000000000000766f7465",
		"AcceptorHash":"0x0000000000000000000000000000000000000000000000000000000000000001",
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x97098f7b39cfda4c97b1d2feac29d6a338ab712760c9dca5e55fea889ab14156",
		"amount":"10",
		"create_time":"0x16af74b89e0",
		"order_buy_type":"only_price",
		"order_token_type":"BRC",
		"order_type":"buy",
		"price":"1"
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
Amount           : the number of tokens
create_time      : the timestamp from which a match is made
order_buy_type   : limited price(only_price),  market price(all_price)
order_token_type : the currency type, FUEL and BRC
order_type       : "buy" means buy, "sell" means sell
price            : the unit price
```









