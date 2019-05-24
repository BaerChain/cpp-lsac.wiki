## BaerChain撮合系统RPC接口

### 获取交易池中存在的订单
*	请求

```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["buy", "BRC", "10","-1"],"id":1}
```

*	指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["buy", "BRC", "10","-1"],"id":1}' http://10.0.0.41:18545
```


* 参数说明
```
method : [必填] 方法名，如：brc_getPendingOrderPool
params : [必填] 参数列表，数组结构
         > 数组下标0 ： 买、卖类型，buy表示买、sell表示卖(本例为"buy")
         > 数组下标1 ： 币种类型，分BRC和FUEL两种(本例为"BRC")
         > 数组下标2 ： 数据量，默认为10
         > 数组下标3 ： 区块高度,-1表示最新

```

* 返回结果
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
* 返回参数说明
```
result           : json-object array交易数组
Address          : 挂单地址
Hash             : 等待撮合的交易hash
price            : 单价 
token_amount     : 数量
source_amount    : 已成交数量
create_time      : 等待撮合交易发起的时间戳
order_type       : 买卖类型，buy表示买，sell表示卖
order_token_type : 币种类型，FUEL、BRC两种类型
order_buy_type   : 限价only_price、市价all_price
```


### 获取指定地址的撮合交易

*	请求：
```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}
```

*	指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}' http://10.0.0.41:18545
```

* 参数说明
```
method : [必填]，方法名，如：brc_getPendingOrderPoolForAddr
params : [必填]，参数列表，数组结构
         > 数组下标0 ：地址，如：0xffe917db507e44e0a050227708f6af7ecf21790c
         > 数组下标1 ：数据量，默认为10
         > 数组下标2 ：区块高度 -1表示最新
```
*	返回结果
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
* 参数说明
```
result           : json-object array,交易数组
Address          : 挂单地址,如：0xffe917db507e44e0a050227708f6af7ecf21790c
Hash             : 等待撮合的交易hash，如：0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1
price            : 单价
token_amount     : 数量
source_amount    : 已成交数量
create_time      : 等待撮合交易发起的时间戳,如："0x16a3a263a71"
order_type       : 买卖类型，buy表示买，sell表示卖
order_token_type : 币种类型，FUEL、BRC两种类型
order_buy_type   : 限价only_price、市价all_price
```


### 获取已经成功的撮合交易
*	请求：
```
{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "-1"],"id":1}
```

*	指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "-1"],"id":1}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名，如：brc_getSuccessPendingOrder 
params : 数组结构，参数列表
         > 数组下标0 : 交易量,默认为100
         > 数组下标1 : 区块高度,-1表示最新
```

*	返回结果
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

* 参数说明
```
result           : json-object array,交易数组
Address          : 等待撮合的地址,如："0xffe917db507e44e0a050227708f6af7ecf21790c"
Acceptor         : 新上撮合交易的地址，如："0x06053014f6970d23048d1a5766e5927f680dc3a2"
Hash             : 等待撮合的交易hash，如："0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1" 
AcceptorHash     : 新上撮合交易的hash，如："0xb00383ab66d909027c512a6a4b34e7681cc95d37b2e9576861c4b1332f876993"
price            : 单价
amount           : 数量
create_time      : 等待撮合交易发起的时间戳，如："0x16a3a263a71"
order_type       : 买卖类型 buy表示买，sell表示卖
order_token_type : 币种类型，FUEL和BRC两种
order_buy_type   : 限价only_price、市价all_price
```
