### brc_getTransactionByHash : 通过交易哈希查询交易信息
* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionByHash","params":["0xab45b5f8b7fc89bcd01dc7b84e90f14286ceafe169245034e0cf456dffee3fe1"],"id":17}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByHash","params":["0xab45b5f8b7fc89bcd01dc7b84e90f14286ceafe169245034e0cf456dffee3fe1"],"id":17}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名，如：brc_getTransactionByHash
params : 数组结构，参数列表
         > 数组下标0：交易hash，默认只有一个参数
```

* 返回结果

```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5f98",
		"blockHash": "0x542e115ef0336eeaf3c3d5ea2d1909ff8b51dd33c6703c91507cab00b13426da",
		"blockNumber": "0x339",
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"gas": "0x138080",
		"gasPrice": "0x5",
		"hash": "0x3c6d96f5fc5cb978e04684532ab9fbdea6e1a8d49f688be31d66f192520e2443",
		"input": "0xf3b2f10294e79fead329b69540142fabd881099c04424cc49f94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
		"nonce": "0xd",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"value": "0x0"
	}
}
```



* 参数说明
```
baseGas		 : gas基础数量
blockHash        : 区块哈希
blockNumber      : 区块高度
from             : 交易发起人
gas		 : gas数量
gasPrice	 : 单价
hash             : 交易哈希
input		 : 交易的序列化数据
nonce            : 交易记录数
to               : 固定地址
transactionIndex : 区块中的交易序号
value		 : 数值  
```