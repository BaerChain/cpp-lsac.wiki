## 提交交易
* 请求
```
{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}
```
> 注：在所有交易前必须先解锁转出账户

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}' http://10.0.0.41:18545
```
* 指令参数说明
```
"method" : [必填] 方法名，如：brc_sendRawTransaction
"params" : [必填] 参数列表，如：①
```

> ①签名交易的raw值,string类型，如下：
```
"0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"
```

* 返回示例
```json
{
    "id": 12,
	"jsonrpc": "2.0",
	"result": "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3"
}
```
* 返回参数说明
```
"result" : "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3" 交易hash
```



### 解析交易数据
* 请求
```
'{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8968005831388009400000000000000000000000000000000766f746580b6f5b4f30294cccc7a30bf688c060524dfd759fe2627ed3387bc94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a00026a025558263644754242d8488873590512926b53039c8f10676a5454cf38558c783a0772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea"],"id":17}'
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8968005831388009400000000000000000000000000000000766f746580b6f5b4f30294cccc7a30bf688c060524dfd759fe2627ed3387bc94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a00026a025558263644754242d8488873590512926b53039c8f10676a5454cf38558c783a0772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea"],"id":17}' http://10.0.0.41:18545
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
		"data": "0xf5b4f30294cccc7a30bf688c060524dfd759fe2627ed3387bc94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a000",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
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

### 解析序列化数据
* 请求
```
'{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}'
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名
params : 参数,即需要解析的序列化数据,必须为已经确认的几种自定义交易的序列化数据如:1. vote; 2. brcTranscation; 3. pendingOrder; 4. cancelPendingOrder以及receivingincome,其余均视作无效数据
```
#### 返回结果,以下提供几种实例,具体返回以实际为准
* 返回结果1 如果单笔brcTranscation转账交易
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0xd0e89b32875f5a1d68ecbfb3995263adc3439bea",
		"transcation_numbers": "0x3b9aca00",
		"transcation_type": "0x2",
		"type": "0x2"
	}]
}
```
* 返回结果2 如果两笔brcTranscation转账交易,多笔则包含更多
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0x042610e447c94ff0824b7aa89fab123930edc805",
		"transcation_numbers": "0x10000",
		"transcation_type": "0x2",
		"type": "0x2"
	}, {
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0xeee227766ba28fa6abc9ec8fea0c56188bbd54c5",
		"transcation_numbers": "0x10000",
		"transcation_type": "0x2",
		"type": "0x2"
	}]
}
```
* 如果是挂单pendingOrder交易
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"buy_type": "0x1",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"num": "0x2710",
		"pendingorder_type": "0x1",
		"price": "0x2710",
		"token_type": "0x1",
		"type": "0x3"
	}]
}
```

* 如果是vote交易
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"type": "0x1",
		"vote_numbers": "0xa",
		"vote_type": "0x1"
	}]
}
```

* 如果传入的数据的不正确(包括部署合约和执行合约均不解析),则会返回以下错误
```
{
	"error": {
		"code": 0,
		"data": null,
		"message": "Invalid data format!"
	},
	"id": 1,
	"jsonrpc": "2.0"
}
```


### 获取账户信息
* 请求：
```
{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params：["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名,如：brc_getBalance
params : 数组结构，参数列表
         > 数组下标0 : 账户地址，如：0xffe917db507e44e0a050227708f6af7ecf21790c
         > 数组下标1 : 区块情况（可传入值为:latest,earliest,pending),默认传latest,表示最新区块
```
* 返回结果1
```
{
	"id": 9,
	"jsonrpc": "2.0",
	"result": {
		"Address": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"BRC": "0xa4d88ddd94000",
		"FBRC": "0x0",
		"FBalance": "0x0",
		"balance": "0xa4d88ddafb848",
		"ballot": "0x0",
		"cookieinsummury": "0x0",
		"nonce": "0x3",
		"poll": "0x0",
		"vote": null
	}
}
```
* 返回结果2
```
{
	"id": 22,
	"jsonrpc": "2.0",
	"result": {
		"Address": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"BRC": "0xa0ddd70e38900",
		"FBRC": "0x0",
		"FBalance": "0x0",
		"balance": "0xa4d88dd7129ac",
		"ballot": "0x1869e",
		"cookieinsummury": "0x681654",
		"nonce": "0x18",
		"poll": "0x1",
		"vote": [{
			"Address": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
			"vote_num": "0x1"
		}, {
			"Address": "0xdb1874c67cf3628690c795f0553e0e2904b02ffd",
			"vote_num": "0x2"
		}]
	}
}
```

* 参数说明
```
Address     		: 账户地址，如：0x042610e447c94ff0824b7aa89fab123930edc805
BRC         		: 账户地址拥有的链币数量
FBRC        		: 账户地址被冻结的链币数量
FBalance    		: 账户地址被冻结的燃料币数量
balance     		: 账户地址拥有的燃料币数量
ballot      		: 账户地址可投出的票数
cookieinsummury		: 出块收益
poll        		: 地址如果是竞选地址，则是其他账户投给该账户的票数
nonce       		: 记录交易发送者的次数
vote        		: 投票情况
			> 为null表示没有被投票
			> 有数据,则记录给哪些地址投了票
				> Address	: 记录被投票者地址
				> vote_num  	: 记录给被投票者投的票数
```

### 获取区块高度
* 请求
```
{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名，如：brc_blockNumber
params : 参数列表，默认为空
```
* 返回结果
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": "0x10e1"
}
```
* 参数说明
```
result : 当前区块高度
```

### 获取指定区块的信息
* 请求
```
{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["17", true],"id":1}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["17", true],"id":1}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名,如：brc_getBlockByNumber
params : 数组结构，参数列表
         > 数组下标0：区块高度，如：17
         > 数组下标1：指定返回参数是否包含交易信息，默认为：true
```

* 返回结果
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"author": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"extraData": "0xd68094302e392e302b2b32313163524c696e7578474e55",
		"gasLimit": "0x100000000",
		"gasUsed": "0x5f98",
		"hash": "0xcfa5fedfd8195abb2f1556f240f49a0769925016677cabf9ed1bde6457993503",
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"miner": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"number": "0xbd",
		"parentHash": "0x30cc261ca32244bdaaa4b7ae4c918268c1b4fd72407fd92ce4948eb37a71f4fb",
		"receiptsRoot": "0x22c688cf462219b87d78ea5efeb8f7fe39a426b3ca35bfcfe489f3fa5f23f1d4",
		"sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
		"sign": "0x9cfe4a0ccc8542bf704597d5299f60dd27d69f002b508d2300cd90560b806248711b766ceb2cda237061b333edc763069d3e5d82c9a1ee2641257c00d0578f6401",
		"size": "0x4a",
		"stateRoot": "0xfae894e0477a92bd26c7e1b8bb75545b51e52e791d34dee7d7530d9c6419a2e8",
		"timestamp": "0x16c812f4718",
		"totalDifficulty": "0xed8",
		"transactions": [{
			"baseGas": "0x5f98",
			"blockHash": "0xcfa5fedfd8195abb2f1556f240f49a0769925016677cabf9ed1bde6457993503",
			"blockNumber": "0xbd",
			"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
			"gas": "0x138080",
			"gasPrice": "0x5",
			"hash": "0xdd550ae2b530f9388a2d552c9f6cf7a2ccbdb07eb4a0acb802347d4492c22ee9",
			"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
			"nonce": "0x2",
			"r": "0xa624b1abd0614cc73d7f8b223fa6dac5f2ff25b0df9c4cd901cc6d6c187b4137",
			"s": "0x445e4ec03aa41ad9a1693445b87fb29e99992bf082cede9de28baca5df6ef007",
			"to": "0x00000000000000000000000000000000766f7465",
			"transactionIndex": "0x0",
			"v": "0x1",
			"value": "0x0"
		}],
		"transactionsRoot": "0x0ec3678572758a83fa8437923e931e23dc3ef42f986dc265ecdbc56ee7681588",
		"uncles": []
	}
}

```



* 参数说明

```
author           : 出块地址
extraData        : 额外信息
gasLimit         : 区块定义的燃料上限
gasUsed          : 区块实际使用的燃料数量
hash             : hash值
logsBloom        : 布朗过滤器
miner            : 矿工地址
number           : 区块高度
parentHash       : 父区块哈希
receiptsRoot     : 收据哈希
sha3Uncles       : 叔块哈希
sign             : 区块签名
size             : 区块大小
stateRoot        : 状态哈希
timestamp        : 区块时间戳
totalDifficulty  : 区块总难度
transactions     : 区块包含交易
        > baseGas	: 此交易实际消耗的燃料值
        > blockHash : 此交易所在区块的区块哈希
        > blockNum  : 此交易所在区块的区块高度
        > from		: 交易发起人
        > gas		: 此交易预期给定的燃料值
        > gasPrice	: 此交易实际燃料单价
        > hash		: 此交易的hash值
	> input		: 交易或合约的序列化数据
        > nonce		: 交易发起人的交易数量,每次发起一笔交易nonce+1
        > v 		: 交易签名
        > r 		: 交易签名
        > s 		: 交易签名
        > to 		: 固定地址
        > value 	: 交易数量,自定义交易时数量为0
transactionsRoot : 区块交易总哈希
uncles           : 区块叔块
```

### 通过交易哈希查询交易信息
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
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"gas": "0x138080",
		"gasPrice": "0x5",
		"hash": "0x3c6d96f5fc5cb978e04684532ab9fbdea6e1a8d49f688be31d66f192520e2443",
		"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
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
### 通过区块哈希查询区块
* 请求
```
{"jsonrpc":"2.0","method":"brc_getBlockByHash","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",true],"id":17}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockByHash","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",true],"id":17}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名,如：brc_getBlockByHash
params : 数组结构，参数列表
         > 数组下标0：区块哈希，如：0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a
         > 数组下标1：指定返回参数是否包含交易信息，默认为：true
```

* 返回结果
```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"author": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"extraData": "0xd68094302e392e302b2b32313163524c696e7578474e55",
		"gasLimit": "0x100000000",
		"gasUsed": "0x5f98",
		"hash": "0xc13c96ac7f6456cfc51a893db809b968b842be0a7f5cb1a6f099ec1a05c3afb1",
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"miner": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"number": "0xa",
		"parentHash": "0x02e17ab283e1533df680a748938b38a79f955f58682130ebdc02ed8f00a66c22",
		"receiptsRoot": "0x22c688cf462219b87d78ea5efeb8f7fe39a426b3ca35bfcfe489f3fa5f23f1d4",
		"sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
		"sign": "0xe535b3abd8ae1574ef4870587ca3cb6c29701659cdef214f5c51b385d55861ae7d45c8534485e6d49d93a8f0f857cd259a4f725b1eceb51de23f16b71201f25f00",
		"size": "0x48",
		"stateRoot": "0x4f9dd28259090b3946f9c94a39e6e1f04e46433b3b80943b5f752304d598b7b4",
		"timestamp": "0x16c811ee3c8",
		"totalDifficulty": "0xdc",
		"transactions": [{
			"baseGas": "0x5f98",
			"blockHash": "0xc13c96ac7f6456cfc51a893db809b968b842be0a7f5cb1a6f099ec1a05c3afb1",
			"blockNumber": "0xa",
			"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
			"gas": "0x138080",
			"gasPrice": "0x5",
			"hash": "0xfad645eb5c77dc8bed9ef51b88f8130b80b25c3884ab4f8b0f3afbb4770943cd",
			"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
			"nonce": "0x1",
			"r": "0xf11dcb619d626f5cc427a58a28835a88fb03505d33420e0c8e412fc30cba4890",
			"s": "0x503afee857237caf2cb7cd0da80c56a61725e5d6930ed91173f380c9062f8648",
			"to": "0x00000000000000000000000000000000766f7465",
			"transactionIndex": "0x0",
			"v": "0x1",
			"value": "0x0"
		}],
		"transactionsRoot": "0x3263f9005b856915f42427ded1ede61eca74eff8ffa7248c94553d91bce77c7b",
		"uncles": []
	}
}

```

* 参数说明

```
author           : 出块地址
extraData        : 额外信息
gasLimit         : 区块定义的燃料上限
gasUsed          : 区块实际使用的燃料数量
hash             : hash值
logsBloom        : 布朗过滤器
miner            : 矿工地址
number           : 区块高度
parentHash       : 父区块哈希
receiptsRoot     : 收据哈希
sha3Uncles       : 叔块哈希
sign             : 区块签名
size             : 区块大小
stateRoot        : 状态哈希
timestamp        : 区块时间戳
totalDifficulty  : 区块总难度
transactions     : 区块包含交易
        > baseGas   : 此交易实际消耗的燃料值
        > blockHash : 此交易所在区块的区块哈希
        > blockNum  : 此交易所在区块的区块高度
        > from      : 交易发起人
        > gas       : 此交易预期给定的燃料值
        > gasPrice  : 此交易实际燃料单价
        > hash      : 此交易的hash值
	> input		: 交易或合约的序列化数据
        > nonce     : 交易发起人的交易数量,每次发起一笔交易nonce+1
        > v         : 交易签名
        > r         : 交易签名
        > s         : 交易签名
        > to        : 固定地址
        > value     : 数值
transactionsRoot : 区块交易总哈希
uncles           : 区块叔块
```

### 根据指定区块高度和索引查询交易信息
* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionByBlockNumberAndIndex","params":["947","0"],"id":17}

```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockNumberAndIndex","params":["947","0"],"id":17}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名
params : 数组结构，参数列表
         > 数组下标0：区块高度 or 区块哈希，如： 0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a or 947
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

### 根据指定区块hash和索引查询交易信息
* 请求
```
'{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7","0"],"id":17}'

```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7","0"],"id":17}' http://10.0.5.40:8111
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

### 获取交易凭证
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
 
### 获取链ID
* 请求
```
{"jsonrpc":"2.0","id":20,"method":"brc_chainId","params":[]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":20,"method":"brc_chainId","params":[]}' http://10.0.0.41:18545
```
* 参数说明
```
method : 方法名, 如：brc_chainId
params : 数组结构，默认为空
```

### 返回示例
```json
{
	"id": 20,
	"jsonrpc": "2.0",
	"result": "0x23"
}
```
* 参数说明
```
result : 表示的链ID，十六进制
```

### 查询所有竞选人和对应票数
* 请求
```
{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名，如：brc_getVoted
params : 数组结构，参数列表 
         > 数组下标0 : 账户地址
         > 数组下标1 : 区块情况（可传入值为:latest,earliest,pending),默认传latest,表示最新区块
```

### 返回结果
```json
{
  "id": 9,
  "jsonrpc": "2.0",
  "result": {
    "total_voted_num": "0x2",
    "vote": [{
      "address": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
      "voted_num": "0x2"
    }]
  }
}
```
* 参数说明
```
result          : json-object array, 地址对应票数
total_voted_num : 总投出票数
vote            : 投票数组，显示给哪些地址投票信息
                  > address   : 被投票的地址 
                  > voted_num : 被投票的数量
```










