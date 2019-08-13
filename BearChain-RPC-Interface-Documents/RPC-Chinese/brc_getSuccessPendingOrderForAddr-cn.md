## BaerChain撮合系统RPC接口
### brc_getSuccessPendingOrderForAddr : 获取指定地址已经撮合成功的交易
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













