## BaerChain撮合系统RPC接口
### brc_getPendingOrderPoolForAddr : 获取已经成功的撮合交易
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