## BaerChain coupling system RPC interface

### Get orders that exist in the trading pool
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
### Gets the matching transaction at the specified address
* request:
```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec", "10", "latest"],"id":1}
```
* Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec", "10", "latest"],"id":1}' http://10.0.0.41:18545
```
* Parameter description
```
method : [required], the method name, such as: brc_getPendingOrderPoolForAddr
params : [required], parameter list, array structure
         > array index 0 : Originator address, such as: 0 xffe917db507e44e0a050227708f6af7ecf21790c
         > array index 1 : data size, default is 10
         > array index 2 : block height (passable value: latest, earliest, pending), default passes: latest,represents the latest block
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
		"order_token_type":"FUEL",
		"order_type":"sell",
		"price":"100000000",
		"source_amount":"10000000000",
		"token_amount":"10000000000"},
           {
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x6f4d0684e25cb76930ae5965b627e56b0c4a030231b83a7f6b1b8e21e48e5819",
		"create_time":"0x16afe6f1d40",
		"order_token_type":"FUEL",
		"order_type":"sell",
		"price":"100000000",
		"source_amount":"10000000000",
		"token_amount":"10000000000"
}]
}
```
* parameter description
```
result           : json-object array, transaction array
Address          : Address are cancelled, such as: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec
Hash             : waiting for broker trading Hash
create_time      : the timestamp from which the transaction was initiated
order_token_type : the currency type, FUEL(Cookie)
order_type       : "buy" means buy, "sell" means sell
price            : the unit price(8-bit precision, such as: unit price is 1, then enter 100000000)
source_amount    : total number of hangs(8-bit precision, such as: sell 1 cookie, it is 100000000)
token_amount     : the number of outstanding transactions(8-bit precision, such as: the number of unfilled is 0.8, it is 80000000)
```
### Get the matching transaction that has succeeded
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



### Get transaction whose specified address has been pinched successfully 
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








