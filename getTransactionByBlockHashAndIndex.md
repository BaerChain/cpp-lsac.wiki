### 获取交易
* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0xf65ad7f07d991a93ffd3e7f6d45fab3c0f6022b55c7dd53b5c615477ccbc88eb", "0x1"],"id":1}
```
* 指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0xf65ad7f07d991a93ffd3e7f6d45fab3c0f6022b55c7dd53b5c615477ccbc88eb", "0x1"],"id":1}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名, 如：brc_getTransactionByBlockHashAndIndex
params : 数组结构，参数列表
         > 数组下标0 : 区块hash
         > 数组下标1 : 表示第N个交易
```

### 返回参数
* 返回示例
```json
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"blockHash": "0xc04789e10d475f214ef39049b2b388701a42c9e7077bd894848fa205b87c4c16",
		"blockNumber": "0x14d",
		"data": [{
			"m_to": "0x042610e447c94ff0824b7aa89fab123930edc805",
			"m_transcation_numbers": "0x1",
			"m_transcation_type": "0x2",
			"type": "0x2"
		}],
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"gas": "0x138080",
		"gasPrice": "0x5",
		"hash": "0x00a3293d2a27e87ab6e6b87fbe4415dbabfd639be97395473818687fa1c2552c",
		"input": "0xefaeed0294000000000000000000000000000000000000000094042610e447c94ff0824b7aa89fab123930edc8050101",
		"nonce": "0x136",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"value": "0x0"
	}
}
```
* 参数说明
```
result           : json-object,交易数据
blockHash        : 区块hash
blockNumber      : 区块高度
data			 : 交易的json数据,及input的解析数据
				   > 本例为转账交易,挂单 投票 撤单等交易类似
from             ：from交易地址
gas              : gas数量
gasPrice         : gas单价
hash             : 交易hash
input            : 输入值
nonce            : nonce值
to               : to交易地址
transactionIndex : 交易索引
value            : 交易值
```
