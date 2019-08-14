### brc_getTransactionByBlockHashAndIndex : 根据指定区块hash和索引查询交易信息
* 请求
```
'{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7","0x0"],"id":17}'

```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7","0x0"],"id":17}' http://10.0.5.40:8111
```

* 参数说明
```
method : 方法名
params : 数组结构，参数列表
         > 数组下标0：区块哈希
         > 数组下标1：指定区块中交易序号
```

* 返回结果
```json
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5f98",
		"blockHash": "0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7",
		"blockNumber": "0x11d",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"gas": "0x138080",
		"gasPrice": "0x5",
		"hash": "0x43439f12c70fcd32e5a4e8d76429a105308ba8ced9b10b7acfea266361278539",
		"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
		"nonce": "0x3",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"value": "0x0"
	}
}

```

* 参数说明
```
baseGas		 : 基础gas
blockHash        : 区块哈希
blockNumber      : 区块高度
from             : 交易发起人
gas		 : gas数量
gasPrice	 : 单价
hash             : 交易哈希
input		 : 交易或合约的序列化数据
nonce            : 交易记录数
to               : 固定地址
transactionIndex : 区块中的交易序号
value		 : 数值 
```