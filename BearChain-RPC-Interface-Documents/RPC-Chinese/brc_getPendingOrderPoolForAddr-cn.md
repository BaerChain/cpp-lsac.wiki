## BaerChain撮合系统RPC接口
### brc_getPendingOrderPoolForAddr : 获取指定地址的撮合交易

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

