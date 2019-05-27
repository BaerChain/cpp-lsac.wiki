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
		"blockHash": "0xf65ad7f07d991a93ffd3e7f6d45fab3c0f6022b55c7dd53b5c615477ccbc88eb",
		"blockNumber": "0x487",
		"from": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"gas": "0x15f90",
		"gasPrice": "0x4a817c800",
		"hash": "0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954",
		"input": "",
		"nonce": "0x7",
		"to": "0xffff19f5ada6a28821ce0ed74c605c8c086ceb35",
		"transactionIndex": "0x0",
		"value": "0x1"
	}
}
```
* 参数说明
```
result           : json-object,交易数据
blockHash        : 区块hash
blockNumber      : 区块高度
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
