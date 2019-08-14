### brc_getBlockByNumber : 获取指定区块的信息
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
         > 数组下标0：区块高度，如：17,10进制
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