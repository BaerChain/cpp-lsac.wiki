### 解析序列化数据
* 请求
```
'{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294e79fead329b69540142fabd881099c04424cc49f94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294e79fead329b69540142fabd881099c04424cc49f94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}'
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294e79fead329b69540142fabd881099c04424cc49f94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294e79fead329b69540142fabd881099c04424cc49f94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}' http://10.0.0.41:18545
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
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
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
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"to": "0x042610e447c94ff0824b7aa89fab123930edc805",
		"transcation_numbers": "0x10000",
		"transcation_type": "0x2",
		"type": "0x2"
	}, {
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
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
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"num": "0x2540be400",
		"price": "0x2540be400",
		"token_type": "0x1",
		"type": "0x1"
	}]
}
```

* 如果是vote交易
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"to": "0xe79fead329b69540142fabd881099c04424cc49f",
		"type": "0x1",
		"vote_numbers": "0xa",
		"vote_type": "0x1"
	}]
}
```

### 获取账户信息
* 请求：
```
{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params：["0xffe917db507e44e0a050227708f6af7ecf21790c","-1"]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","-1"]}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名,如：brc_getBalance
params : 数组结构，参数列表
         > 数组下标0 : 账户地址，如：0xffe917db507e44e0a050227708f6af7ecf21790c
         > 数组下标1 : 获取最新区块的账户余额（默认为：-1）
```
* 返回结果1
```
{
	"id": 9,
	"jsonrpc": "2.0",
	"result": {
		"Address": "0xe79fead329b69540142fabd881099c04424cc49f",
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
		"Address": "0xe79fead329b69540142fabd881099c04424cc49f",
		"BRC": "0xa0ddd70e38900",
		"FBRC": "0x0",
		"FBalance": "0x0",
		"balance": "0xa4d88dd7129ac",
		"ballot": "0x1869e",
		"cookieinsummury": "0x681654",
		"nonce": "0x18",
		"poll": "0x1",
		"vote": [{
			"Address": "0xe79fead329b69540142fabd881099c04424cc49f",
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
				> vote_num  : 记录给被投票者投的票数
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
			"from": "0xe79fead329b69540142fabd881099c04424cc49f",
			"gas": "0x138080",
			"gasPrice": "0x5",
			"hash": "0xdd550ae2b530f9388a2d552c9f6cf7a2ccbdb07eb4a0acb802347d4492c22ee9",
			"input": "0xf3b2f10294e79fead329b69540142fabd881099c04424cc49f94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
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
        > to 		: 交易接收人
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
baseGas		: gas基础数量
blockHash        : 区块哈希
blockNumber      : 区块高度
from             : 交易发起人
gas			: gas传入数量
gasPrice		: 单价
hash             : 交易哈希
input			 : 交易的序列化数据
nonce            : 交易记录数
to               : 交易接收人
transactionIndex : 区块中的交易序号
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
			"from": "0xe79fead329b69540142fabd881099c04424cc49f",
			"gas": "0x138080",
			"gasPrice": "0x5",
			"hash": "0xfad645eb5c77dc8bed9ef51b88f8130b80b25c3884ab4f8b0f3afbb4770943cd",
			"input": "0xf3b2f10294e79fead329b69540142fabd881099c04424cc49f94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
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
        > to        : 交易接收人
        > value     : 交易数量,自定义交易时数量为0
transactionsRoot : 区块交易总哈希
uncles           : 区块叔块
```

### 查询指定区块的某笔交易
* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a","0"],"id":17}

or

{"jsonrpc":"2.0","method":"brc_getTransactionByBlockNumberAndIndex","params":["947","0"],"id":17}

```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a","0"],"id":17}' http://10.0.0.41:18545

or

curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockNumberAndIndex","params":["947","0"],"id":17}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名,如：brc_getTransactionByBlockHashAndIndex  or   brc_getTransactionByBlockNumberAndIndex
params : 数组结构，参数列表
         > 数组下标0：区块高度 or 区块哈希，如： 0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a or 947
         > 数组下标1：指定区块中第几笔交易，从0开始
```

* 返回结果1 (本例为转账交易,其他交易以实际返回为准)
```json
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "baseGas": "0x5f94",
        "blockHash": "0xd0b053266ccf7c58c7abab01aa953eebe74da491ce926128395f048f37393a33",
        "blockNumber": "0x11",
        "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "gas": "0x138800",
        "gasPrice": "0xd",
        "hash": "0x64537b4a6f0071d2e1d79cb37d0f83bffd2afd86593e081ff74ab70af4d10dfe",
        "nonce": "0x0",
        "to": "0x00000000000000000000000000000000766f7465",
        "transactionIndex": "0x0",
        "txData": [
            {
                "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
                "to": "0x042610e447c94ff0824b7aa89fab123930edc804",
                "transcation_numbers": "0x989680",
                "transcation_type": "0x2",
                "type": "0x2"
            }
        ],
        "value": "0x0"
    }
}

```

* 返回结果2 (本例为部署合约,其他交易以实际返回为准)
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "baseGas": "0x3f50c",
        "blockHash": "0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",
        "blockNumber": "0x3b3",
        "data": "6080604052604080519081016040528060018152602001600181525060076000820151816000015560
                        208201518160010155505034801561003f57600080fd5b50336000806101000a81548173fffffffffffffffffff
                        fffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff160217905550610cb2
                        8061008f6000396000f30060806040526004361061011d576000357c01000000000000000000000000000000000
                        00000000000000000000000900463ffffffff1680631a0f807f1461012257806321367521146101395780632758
                        be03146101505780633a837603146101825780633b9eac4b146101c35780634e70b1dc146101ee5780635499dcd
                        414610219578063598aaf8c146102305780635e46e5901461025b57806362a709f61461028d57806365b9b43114
                        6102a45780638da5cb5b146102ec5780638fc9f64f14610343578063928607c21461035a57806393af578d14610
                        371578063995e9228146103a0578063b18ba7f9146103ef578063b8dda9c71461043a578063c15bae841461047b
                        578063d81e866e1461050b578063e71b8b9314610522575b600080fd5b34801561012e57600080fd5b506101376
                        105b2565b005b34801561014557600080fd5b5061014e610678565b005b34801561015c57600080fd5b50610165
                        6107b8565b604051808381526020018281526020019250505060405180910390f35b34801561018e57600080fd5
                        b506101ad600480360381019080803590602001909291905050506107ca565b6040518082815260200191505060
                        405180910390f35b3480156101cf57600080fd5b506101d86107e6565b604051808281526020019150506040518
                        0910390f35b3480156101fa57600080fd5b506102036107ec565b60405180828152602001915050604051809103
                        90f35b34801561022557600080fd5b5061022e6107f2565b005b34801561023c57600080fd5b506102456109ac5
                        65b6040518082815260200191505060405180910390f35b34801561026757600080fd5b506102706109c7565b60
                        4051808381526020018281526020019250505060405180910390f35b34801561029957600080fd5b506102a2610
                        9d9565b005b3480156102b057600080fd5b506102cf60048036038101908080359060200190929190505050610a
                        2b565b604051808381526020018281526020019250505060405180910390f35b3480156102f857600080fd5b506
                        10301610a4f565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffff
                        ffffffffffffffffffff16815260200191505060405180910390f35b34801561034f57600080fd5b50610358610
                        a74565b005b34801561036657600080fd5b5061036f610a76565b005b34801561037d57600080fd5b5061038661
                        0a78565b604051808215151515815260200191505060405180910390f35b3480156103ac57600080fd5b506103d
                        56004803603810190808035906020019092919080359060200190929190505050610a8b565b6040518082151515
                        15815260200191505060405180910390f35b3480156103fb57600080fd5b5061042460048036038101908080359
                        06020019092919080359060200190929190505050610ab6565b6040518082815260200191505060405180910390
                        f35b34801561044657600080fd5b5061046560048036038101908080359060200190929190505050610ad5565b6
                        040518082815260200191505060405180910390f35b34801561048757600080fd5b50610490610aed565b604051
                        8080602001828103825283818151815260200191508051906020019080838360005b838110156104d0578082015
                        1818401526020810190506104b5565b50505050905090810190601f1680156104fd578082038051600183602003
                        6101000a031916815260200191505b509250505060405180910390f35b34801561051757600080fd5b506105206
                        10b8b565b005b34801561052e57600080fd5b50610537610be8565b604051808060200182810382528381815181
                        5260200191508051906020019080838360005b8381101561057757808201518184015260208101905061055c565
                        b50505050905090810190601f1680156105a45780820380516001836020036101000a031916815260200191505b
                        509250505060405180910390f35b3373ffffffffffffffffffffffffffffffffffffffff1660008090549061010
                        00a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffff
                        ff16141515610676576040517f08c379a0000000000000000000000000000000000000000000000000000000008
                        15260040180806020018281038252600d8152602001807f4974206e6f74206f776e657221000000000000000000
                        0000000000000000000081525060200191505060405180910390fd5b565b3373fffffffffffffffffffffffffff
                        fffffffffffff166000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffff
                        ffffffffffffffffffffffffffffffffff1614151561073c576040517f08c379a00000000000000000000000000
                        0000000000000000000000000000000815260040180806020018281038252600d8152602001807f4974206e6f74
                        206f776e6572210000000000000000000000000000000000000081525060200191505060405180910390fd5b600
                        06001541415156107b6576040517f08c379a0000000000000000000000000000000000000000000000000000000
                        0081526004018080602001828103825260148152602001807f546865206e756d206973206e6f74207a65726f210
                        0000000000000000000000081525060200191505060405180910390fd5b565b6009806000015490806001015490
                        5082565b6000816001600082825401925050819055506001549050919050565b60025481565b60015481565b337
                        3ffffffffffffffffffffffffffffffffffffffff166000809054906101000a900473ffffffffffffffffffffff
                        ffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff161415156108b6576040517f08c37
                        9a00000000000000000000000000000000000000000000000000000000081526004018080602001828103825260
                        0d8152602001807f4974206e6f74206f776e6572210000000000000000000000000000000000000081525060200
                        191505060405180910390fd5b6000600154141515610930576040517f08c379a000000000000000000000000000
                        00000000000000000000000000000081526004018080602001828103825260148152602001807f546865206e756
                        d206973206e6f74207a65726f2100000000000000000000000081525060200191505060405180910390fd5b6000
                        6002541415156109aa576040517f08c379a00000000000000000000000000000000000000000000000000000000
                        081526004018080602001828103825260118152602001807f54686520737472206973206e6f7420302100000000
                        000000000000000000000081525060200191505060405180910390fd5b565b60006064600160008282540192505
                        081905550600154905090565b60078060000154908060010154905082565b3373ffffffffffffffffffffffffff
                        ffffffffffffff167f40c49945ba7d793e77baa3ead5e1b9af0cdbb91bf123e31ed75f038ed31ce47a600154604
                        0518082815260200191505060405180910390a2565b600b60205280600052604060002060009150905080600001
                        54908060010154905082565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1
                        681565b565b565b600560009054906101000a900460ff1681565b600080600183859060020a9004169050600181
                        14610aaa576000610aad565b60015b91505092915050565b6000818302600160008282540192505081905550600
                        154905092915050565b60066020528060005260406000206000915090505481565b600380546001816001161561
                        01000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600
                        18160011615610100020316600290048015610b835780601f10610b585761010080835404028352916020019161
                        0b83565b820191906000526020600020905b815481529060010190602001808311610b6657829003601f1682019
                        15b505050505081565b3373ffffffffffffffffffffffffffffffffffffffff166000809054906101000a900473
                        ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1614151
                        5610be657600080fd5b565b60048054600181600116156101000203166002900480601f01602080910402602001
                        6040519081016040528092919081815260200182805460018160011615610100020316600290048015610c7e578
                        0601f10610c5357610100808354040283529160200191610c7e565b820191906000526020600020905b81548152
                        9060010190602001808311610c6157829003601f168201915b5050505050815600a165627a7a7230582017b30dd
                        08d7d56aa4c0dc95f4fa895b4017ae3993e58d1554e5f69bd57a4669a0029",
        "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "gas": "0x138800000",
        "gasPrice": "0x5",
        "hash": "0xab45b5f8b7fc89bcd01dc7b84e90f14286ceafe169245034e0cf456dffee3fe1",
        "nonce": "0x1",
        "to": null,
        "transactionIndex": "0x0",
        "value": "0x0"
    }
}
```
* 参数说明
```
blockHash        : 区块哈希
blockNumber      : 区块高度
from             : 交易发起人
hash             : 交易哈希
nonce            : 交易记录数
to               : 交易接收人
transactionIndex : 区块中的交易序号
txData: 交易内容
             > from     : 自定义交易类型的交易发起人（同外层的from）
             > to       : 自定义交易类型的交易接收人（同外层的to）
             > number   : 自定义交易的交易数量
             > type     : 交易类型
             > xxx_type : 自定义交易类型中的其他类型
data             : 如果此笔交易是合约,那么data字段为合约内容 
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
{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","-1"]}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","-1"]}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名，如：brc_getVoted
params : 数组结构，参数列表 
         > 数组下标0 : 账户地址
         > 数组下标1 : 区块高度,-1表示最新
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










