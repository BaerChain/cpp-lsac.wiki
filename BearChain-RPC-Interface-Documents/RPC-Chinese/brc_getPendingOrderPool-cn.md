## BaerChain撮合系统RPC接口
### brc_getPendingOrderPool : 获取交易池中存在的订单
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