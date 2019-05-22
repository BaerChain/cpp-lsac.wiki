## BaerChain撮合系统RPC接口

### 获取交易池中存在的订单
*	请求

```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["buy", "BRC", "10","-1"],"id":1}
```

*	示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["buy", "BRC", "10","-1"],"id":1}' http://10.0.0.41:18545
```

*	提交参数

| 参数名 |  是否必填 | 类型  | 示例  | 说明  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  是 | string  | "brc_getPendingOrderPool"  | 方法名  |
|  params | 是  |  array |  见以下示例 |  参数列表 |

*	params参数说明

|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|是|string|"buy"|买卖类型 buy 或 sell|
|1|是|string|"BRC"|币种类型 BRC 或 FUEL|
|2|是|string|"10"|数据量|

*	返回参数

|  参数名 |  是否必填 | 类型  | 示例  | 说明  |
|------------|------------|------------|------------|------------|
|result|是|json-object array|见以下实例|交易数组|

*	params参数说明

|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|Address|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|挂单地址|
|Hash|是|string|"0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1"|等待撮合的交易hash|
|price|是|string|"2"|单价|
|token_amount|是|string|"2"|数量|
|source_amount|是|string|"1"|已成交数量|
|create_time|是|string|"0x16a3a263a71"|等待撮合交易发起的时间戳|
|order_type|是|string|"buy"|买卖类型 buy sell|
|order_token_type|是|string|"FUEL"|币种 FUEL BRC|
* 返回示例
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


## 获取指定地址的撮合交易

*	请求：
```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}
```

*	示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}' http://10.0.0.41:18545
```

*	提交参数

| 参数名 |  是否必填 | 类型  | 示例  | 说明  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  是 | string  | "brc_getPendingOrderPoolForAddr"  | 方法名  |
|  params | 是  |  array |  见以下示例 |  参数列表 |

*	params参数说明

|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|地址|
|1|是|string|"10"|数据量|
|2|是|string|"-1"|区块高度 -1表示最新|

*	返回参数

|  参数名 |  是否必填 | 类型  | 示例  | 说明  |
|------------|------------|------------|------------|------------|
|result|是|json-object array|见以下实例|交易数组|

* params参数说明

|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|Address|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|挂单地址|
|Hash|是|string|"0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1"|等待撮合的交易hash|
|price|是|string|"2"|单价|
|token_amount|是|string|"2"|数量|
|source_amount|是|string|"1"|已成交数量|
|create_time|是|string|"0x16a3a263a71"|等待撮合交易发起的时间戳|
|order_type|是|string|"buy"|买卖类型 buy sell|
|order_token_type|是|string|"FUEL"|币种 FUEL BRC|

*	返回示例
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

## 获取已经成功的撮合交易
*	请求：

`{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "-1"],"id":1}`

*	示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "-1"],"id":1}' http://10.0.0.41:18545
```

*	提交参数

| 参数名 |  是否必填 | 类型  | 示例  | 说明  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  是 | string  | "brc_getSuccessPendingOrder"  | 方法名  |
|  params | 是  |  array |  见以下示例 |  参数列表 |

*	params参数说明

|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|是|string|"100"|交易量|
|1|是|string|"-1"|区块高度 -1表示最新|

*	返回参数

|  参数名 |  是否必填 | 类型  | 示例  | 说明  |
|------------|------------|------------|------------|------------|
|result|是|json-object array|见以下实例|交易数组|

*	params参数说明

|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|Address|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|等待撮合的地址|
|Acceptor|是|string|"0x06053014f6970d23048d1a5766e5927f680dc3a2"|新上撮合交易的地址|
|Hash|是|string|"0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1"|等待撮合的交易hash|
|AcceptorHash|是|string|"0xb00383ab66d909027c512a6a4b34e7681cc95d37b2e9576861c4b1332f876993"|新上撮合交易的hash|
|price|是|string|"2"|单价|
|amount|是|string|"2"|数量|
|create_time|是|string|"0x16a3a263a71"|等待撮合交易发起的时间戳|
|order_type|是|string|"buy"|买卖类型 buy sell|
|order_token_type|是|string|"FUEL"|币种 FUEL BRC|
|order_buy_type|是|string|"only_price"|限价only_price 市价all_price|

*	返回示例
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