### brc_inspectTransaction : 解析交易数据
* 请求
```
'{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8968005831388009400000000000000000000000000000000766f746580b6f5b4f30294e79fead329b69540142fabd881099c04424cc49f94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a00026a025558263644754242d8488873590512926b53039c8f10676a5454cf38558c783a0772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea"],"id":17}'
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8968005831388009400000000000000000000000000000000766f746580b6f5b4f30294e79fead329b69540142fabd881099c04424cc49f94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a00026a025558263644754242d8488873590512926b53039c8f10676a5454cf38558c783a0772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea"],"id":17}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名
params : 参数,即需要解析的交易数据
```

* 返回结果
```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"data": "0xf5b4f30294e79fead329b69540142fabd881099c04424cc49f94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a000",
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"gas": "0x138800",
		"gasPrice": "0x5",
		"hash": "0x38c6313ce4bcb60e6b94f88f49ca3eae06ba4d265e9c5c396d43c8fbbbc26389",
		"nonce": "0x0",
		"r": "0x25558263644754242d8488873590512926b53039c8f10676a5454cf38558c783",
		"s": "0x772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea",
		"sighash": "0x7fe50e82c5281726f424851a4645e7b8dcce076a81f68df34ee45509e4405d09",
		"to": "0x00000000000000000000000000000000766f7465",
		"v": "0x1",
		"value": "0x0"
	}
}
```
* 参数说明
```
data 		: 序列化数据
from 		: 交易发起地址
gas  		: gas数量
gasPrice 	: 单价
hash 		: 交易hash
nonce 		: 交易发起人的交易数量,每次发起一笔交易nonce+1
r 		: 交易签名
s 		: 交易签名
v 		: 交易签名
to 		: 固定地址
sighash 	: 签名hash
value 		: 数值
```

