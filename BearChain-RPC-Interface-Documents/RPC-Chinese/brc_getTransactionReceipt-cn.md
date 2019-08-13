### brc_getTransactionReceipt : 获取交易凭证
* 请求：
```
{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"],"id":1}
```

* 指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"],"id":1}' http://10.0.0.41:18545
```
* 参数说明
```
method : 方法名，如：brc_getTransactionReceipt
params : 数组结构，参数列表，默认为1个元素
         数组下标0 : 交易hash
```
* 返回结果
```json
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"blockHash": "0xf65ad7f07d991a93ffd3e7f6d45fab3c0f6022b55c7dd53b5c615477ccbc88eb",
		"blockNumber": 1159,
		"contractAddress": "0xbb211c682d917ebf0383e8a3c2e6b4de148a645f",
		"cumulativeGasUsed": "0x5208",
		"from": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"gasUsed": "0x5208",
		"logs": [],
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"stateRoot": "0xa34fc2b8e86f5ae37d66c3cc775fe9fe0891a8a557c4d92dc32f7f20f3e0e131",
                "status": "1",
		"to": "0xffff19f5ada6a28821ce0ed74c605c8c086ceb35",
		"transactionHash": "0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954",
		"transactionIndex": 0
	}
}
```
* 参数说明
```
blockHash         : 交易所在块的哈希
blockNumber       : 交易所在块的编号
contractAddress   : 部署合约时为合约地址；否则为随机值
cumulativeGasUsed : 区块累计gas消耗
from              : 交易发送方地址
gasUsed           : gas消耗
logs              : 本次交易生成的日志对象数组
logsBloom         : bloom过滤器，轻客户端用来快速提取相关日志
stateRoot         : 交易状态根
status            : 交易状态 1表示成功 0表示失败
to                : 交易接收方地址，对于合约创建交易该值为0
transactionHash   : 交易哈希
transactionIndex  : 交易在块内的索引序号
```