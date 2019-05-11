## BaerChain coupling system RPC interface

### Get orders that exist in the trading pool
*	request

`{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["1", "0", "10"],"id":1}`

*	Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["buy", "BRC", "10"],"id":1}' http://10.0.0.41:18545
```

*	Submit parameters

| parameter name |  Required or not | Types of  | Example  | Description  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  yes | string  | "brc_getPendingOrderPool"  | Method name  |
|  params | yes  |  array |  See the example below |  parameter list |

*	Params parameter description

|Array subscript|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|yes|string|"buy"|Trading type buy or sell|
|1|yes|string|"BRC"|Currency type BRC or FUEL|
|2|yes|string|"10"|The amount of data|

*	Return parameter

|  parameter name |  Required or not | Types of  | Example  | Description  |
|------------|------------|------------|------------|------------|
|result|yes|json-object array|See the example below|Trading array|

*	Params parameter description

|Array subscript|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|Address|yes|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|Pending order address|
|Hash|yes|string|"0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1"|Waiting for a suitable transaction hash|
|price|yes|string|"2"|price|
|token_amount|yes|string|"2"|number|
|source_amount|yes|string|"1"|Number of transactions|
|create_time|yes|string|"0x16a3a263a71"|Waiting for the timestamp of the match transaction|
|order_type|yes|string|"buy"|Trading type buy sell|
|order_token_type|yes|string|"FUEL"|Currency FUEL BRC|
* Return example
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


## Get the combined transaction for the specified address

*	request
```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}
```

*	Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}' http://10.0.0.41:18545
```

*	Submit parameters

| parameter name |  Required or not | Types of  | Example  | Description  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  yes | string  | "brc_getPendingOrderPoolForAddr"  | Method name  |
|  params | yes  |  array |  See the example below |  parameter list |

*	Params parameter description

|Array subscript|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|yes|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|address|
|1|yes|string|"10"|The amount of data|
|2|yes|string|"-1"|Block height -1 means the latest|

*	Return parameter

|  parameter name |  Required or not | Types of  | Example  | Description  |
|------------|------------|------------|------------|------------|
|result|yes|json-object array|See the example below|Trading array|

* Params parameter description
|Array subscript|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|Address|yes|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|Pending order address|
|Hash|yes|string|"0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1"|Waiting for a suitable transaction hash|
|price|yes|string|"2"|price|
|token_amount|yes|string|"2"|number|
|source_amount|yes|string|"1"|Number of transactions|
|create_time|yes|string|"0x16a3a263a71"|Waiting for the timestamp of the match transaction|
|order_type|yes|string|"buy"|Trading type buy sell|
|order_token_type|yes|string|"FUEL"|Currency FUEL BRC|

*	Return example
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

## Get a successful match
*	request

`{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "-1"],"id":1}`

*	Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "-1"],"id":1}' http://10.0.0.41:18545
```

*	Submit parameters

| parameter name |  Required or not | Types of  | Example  | Description  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  yes | string  | "brc_getSuccessPendingOrder"  | Method name  |
|  params | yes  |  array |  See the example below |  parameter list |

*	Params parameter description

|Array subscript|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|yes|string|"100"|Trading volume|
|1|yes|string|"-1"|Block height -1 means the latest|

*	Return parameter

|  parameter name |  Required or not | Types of  | Example  | Description  |
|------------|------------|------------|------------|------------|
|result|yes|json-object array|See the example below|Trading array|

*	Params parameter description

|Array subscript|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|Address|yes|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|Waiting for a suitable address|
|Acceptor|yes|string|"0x06053014f6970d23048d1a5766e5927f680dc3a2"|The address of the new upload transaction|
|Hash|yes|string|"0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1"|Waiting for a suitable transaction hash|
|AcceptorHash|yes|string|"0xb00383ab66d909027c512a6a4b34e7681cc95d37b2e9576861c4b1332f876993"|New upload transaction hash|
|price|yes|string|"2"|price|
|amount|yes|string|"2"|number|
|create_time|yes|string|"0x16a3a263a71"|Waiting for the timestamp of the match transaction|
|order_type|yes|string|"buy"|Trading type buy sell|
|order_token_type|yes|string|"FUEL"|Currency FUEL BRC|
|order_buy_type|yes|string|"only_price"|Limit price:only_price market price:all_price|

*	Return example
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