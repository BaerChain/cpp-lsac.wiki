## BaerChain撮合系统RPC接口

### 获取交易池中存在的订单
*	请求

```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["sell", "FUEL", "10","latest"],"id":1}
```

*	指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["sell", "FUEL", "10","latest"],"id":1}' http://10.0.0.41:18545
```


* 参数说明
```
method : [必填] 方法名，如：brc_getPendingOrderPool
params : [必填] 参数列表，数组结构
         > 数组下标0 ： 买、卖类型，buy表示买、sell表示卖(本例为"sell")
         > 数组下标1 ： 币种类型，FUEL(Cookie)
         > 数组下标2 ： 数据量，默认为10
         > 数组下标3 ： 区块高度,(可传入值为:latest,earliest,pending),默认传latest,表示最新区块
```

* 返回结果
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
	"source_amount":"10000000000",
	"token_amount":"100000000000"
}]
}
```
* 返回参数说明
```
result           : json-object array交易数组
Address          : 挂单地址
Hash             : 等待撮合的交易hash
create_time      : 交易发起的时间戳
order_token_type : 币种类型，FUEL(Cookie)
order_type       : 买卖类型，buy表示买，sell表示卖
price            : 单价 (8位精度，如：单价为2，那么则输入200000000)
source_amount    : 总共挂出数量（8位精度，如：卖2个Cookie，则是200000000）
token_amount     : 未成交的数量（8位精度，如：未成交数量为1.8个，则是180000000）
```


### 获取指定地址的撮合交易

*	请求：
```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "latest"],"id":1}
```

*	指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec", "10", "latest"],"id":1}' http://10.0.0.41:18545
```

* 参数说明
```
method : [必填]，方法名，如：brc_getPendingOrderPoolForAddr
params : [必填]，参数列表，数组结构
         > 数组下标0 ：发起交易地址，如：0xe523e7c59a0725afd08bc9751c89eed6f8e16dec
         > 数组下标1 ：数据量，默认为10
         > 数组下标2 ：区块高度，(可传入值为:latest,earliest,pending),默认传latest,表示最新区块
```
*	返回结果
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
* 参数说明
```
result           : json-object array,交易数组
Address          : 挂单地址
Hash             : 等待撮合的交易hash
create_time      : 交易发起的时间戳
order_token_type : 币种类型，FUEL(Cookie)
order_type       : 买卖类型，buy表示买，sell表示卖
price            : 单价(8位精度，如：单价为1，那么则输入100000000)
source_amount    : 总共挂出数量（8位精度，如：卖1个Cookie，则是100000000）
token_amount     : 未成交的数量 (8位精度，如：未成交数量为0.8个，则是80000000）
```


### 获取已经成功的撮合交易
*	请求：
```
{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "latest"],"id":1}
```

*	指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "latest"],"id":1}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名，如：brc_getSuccessPendingOrder 
params : 数组结构，参数列表
         > 数组下标0 : 交易量,默认为100
         > 数组下标1 : 区块高度,(可传入值为:latest,earliest,pending),默认传latest,表示最新区块
```

*	返回结果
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
		"amount":"1000000000",
		"create_time":"0x16af74b89e0",
		"order_buy_type":"only_price",
		"order_token_type":"FUEL",
		"order_type":"buy",
		"price":"100000000"
	}]
}
```

* 参数说明
```
result           : json-object array,交易数组
Acceptor         : 接受撮合交易的地址
Address          : 发起挂单撮合的地址
AcceptorHash     : 被撮合地址的交易的hash
Hash             : 发起撮合交易地址的hash
amount           : 代币的数量(8位精度)
create_time      : 撮合交易发起的时间戳
order_buy_type   : 限价only_price、市价all_price
order_token_type : 币种类型，FUEL(Cookie)
order_type       : 买卖类型 buy表示买，sell表示卖
price            : 单价（8位精度）
```
### 获取指定地址已经撮合成功的交易
*	请求
```
{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrderForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "1562312503000", "1562312603000", "30", "latest"],"id":1}
```
*	指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrderForAddr","params":["0x41ff923c81d7a47f262f9fca7359014cdc19c7f7", "1562312503000", "1562312603000", "30", "latest"],"id":1}' http://10.0.0.41:18545
```
*	参数说明
```
method : [必填]，方法名，如：brc_getSuccessPendingOrderForAddr
params : [必填]，参数例表，数组结构
		 > 数组下标0 : 要查询的地址
		 > 数组下标1 : 开始查询的时间(需要为十进制)
		 > 数组下标2 : 结束查询的世间(必须大于开始查询的时间,时间需要为十进制)
		 > 数组下标3 : 查询的撮合成功的交易数量(最大不能超过50条)
		 > 数组下标4 : 区块高度，(可传入值为:latest,earliest,pending),默认传latest,表示最新区块 
```
*	返回结果
```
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

*	参数说明
```
result           : json-object array,交易数组
Acceptor	 : 接受撮合交易的地址
AcceptorHash	 : 被撮合地址的交易的hash
Address		 : 发起挂单撮合的地址
Hash		 : 发起撮合交易地址的hash
amount		 : 代币的数量(8位精度)
order_buy_type   : 限价only_price、市价all_price
order_token_type : 币种类型，FUEL(Cookie)
order_type       : 买卖类型 buy表示买，sell表示卖
price            : 单价(8位精度)
```












