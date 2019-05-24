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
        > array index 0: buy or sell type 
        > array index 1: currency type, BEC and FUEL(in this case, "buy")
        > array index 2: amount of data, default is 10(in this case, "BRC")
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
		"order_token_type": "BRC",
		"order_buy_type": "only_price"
	}, {
		"Address": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"Hash": "0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1",
		"price": "2",
		"token_amount": "2",
		"source_amount": "1",
		"create_time": "0x16a3a263a71",
		"order_type": "buy",
		"order_token_type": "BRC",
		"order_buy_type": "only_price"
	}]
}
```
* return parameter description
```
result           : json-object array,transaction array
Address          : The address to submit a trade order
Hash             : a Hash that waits for a matching transaction
price            : the unit price
token_amount     : token amount numbers
source_amount    : number of trades made
create_time      : the timestamp that waits for the matchmaking transaction to be initiated
order_type       : "buy" means buy, "sell" means sell
order_token_type : the currency type, FUEL and BRC two types
```
### Gets the matching transaction at the specified address
* request:
```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}
```
* Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}' http://10.0.0.41:18545
```
* Parameter description
```
method : [required], the method name, such as: brc_getPendingOrderPoolForAddr
params : [required], parameter list, array structure
         > array index 0 : address, such as: 0 xffe917db507e44e0a050227708f6af7ecf21790c
         > array index 1 : data size, default is 10
         > array index 2 : block height -1 represents the latest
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
* parameter description
```
result           : json-object array, transaction array
Address          : Address are cancelled, such as: 0xffe917db507e44e0a050227708f6af7ecf21790c
Hash             : waiting for broker trading Hash, such as : 0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1
price            : the unit price
token_amount     : token amount numbers
source_amount    : number of trades made
create_time      : waits for a timestamp to initiate a matchmaking transaction, such as "0x16a3a263a71"
order_type       : "buy" means buy, "sell" means sell
order_token_type : the currency type, FUEL and BRC two types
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
         > Array index 0: volume, default is 100
         > array index 1: block height,-1 is the latest
```
* return result

```json
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"Address": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"Acceptor": "0x06053014f6970d23048d1a5766e5927f680dc3a2",
		"Hash": "0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1",
		"AcceptorHash": "0xb00383ab66d909027c512a6a4b34e7681cc95d37b2e9576861c4b1332f876993",
		"price": "2",
		"amount": "2",
		"create_time": "0x16a3a263a71",
		"order_type": "buy",
		"order_token_type": "FUEL",
		"order_buy_type": "only_price"
	}, {
		"Address": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"Acceptor": "0x06053014f6970d23048d1a5766e5927f680dc3a2",
		"Hash": "0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1",
		"AcceptorHash": "0xb00383ab66d909027c512a6a4b34e7681cc95d37b2e9576861c4b1332f876993",
		"price": "2",
		"amount": "2",
		"create_time": "0x16a3a263a71",
		"order_type": "buy",
		"order_token_type": "FUEL",
		"order_buy_type": "only_price"
	}]
}
```
* parameter description
```
result           : json-object array, transaction array
Address          : 等待撮合的地址,如："0xffe917db507e44e0a050227708f6af7ecf21790c"
Acceptor         : dealmaking on new address, such as: "0x06053014f6970d23048d1a5766e5927f680dc3a2"
Hash             : waiting for broker trading Hash, such as: "0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1"
AcceptorHash     : new dealmaking in the hash, such as: "0xb00383ab66d909027c512a6a4b34e7681cc95d37b2e9576861c4b1332f876993"
price            : the unit price
token_amount     : token amount numbers
source_amount    : number of trades made
create_time      : waits for a timestamp to initiate a matchmaking transaction, such as "0x16a3a263a71"
order_type       : "buy" means buy, "sell" means sell
order_token_type : the currency type, FUEL and BRC two types
order_buy_type   : limited price(only_price), market price(all_price)
```









