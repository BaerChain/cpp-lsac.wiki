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
         > 数组下标1 : 获取最新的账户余额（默认为：latest）
```
* 返回结果
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "Address": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "BRC": "0x3e8",
        "FBRC": "0x0",
        "FBalance": "0x0",
        "balance": "0x56bc75e2d63100000",
        "ballot": "0x0",
        "nonce": "0x0",
        "poll": "0x0",
        "vote": null
      }
}
```

* 参数说明
```
Address     : 账户地址，如：0x042610e447c94ff0824b7aa89fab123930edc805
BRC         : 账户地址拥有的链币数量
FBRC        : 账户地址被冻结的链币数量
FBalance    : 账户地址被冻结的燃料币数量
balance     : 账户地址拥有的燃料币数量
ballot      : 账户地址可投出的票数
poll        : 地址如果是竞选地址，则是其他账户投给该账户的票数
nonce       : 记录交易发送者的次数
vote        : 记录交易发送者的次数
BlockReward : 该账户为出块地址时，记录每次出块所收到的手续费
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
{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["0x10e1",true],"id":17}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["0x10e1",true],"id":17}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名,如：brc_getBlockByNumber
params : 数组结构，参数列表
         > 数组下标0：区块高度，如：0x10e1
         > 数组下标1：指定返回参数是否包含交易信息，默认为：true
```

* 返回结果
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "author": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "extraData": "0xd68094302e392e302b2b62663939444461727769417070",
        "gasLimit": "0x100000000",
        "gasUsed": "0x0",
        "hash": "0xe19bcc1ee2dce1a93134b666a132ce4dbe00b59b315e9d81cdc093cae3428372",
        "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "miner": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "number": "0x10e1",
        "parentHash": "0xc7beff390d8faf8d5e22954989f82e625a92846260ea61fbc9ebb9bda0207c29",
        "receiptsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
        "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
        "sign": "0x1c2558b10b1374da285b9324a06cde475e07e65f753c29dbb0fe9883b90125f439c3dd15c5a7d93c1cd4018dede2d9bc51ee5688168b39154af6677770a9ffe500",
        "size": "0x4d",
        "stateRoot": "0x52d021d3cbc6c19ab7d50e59ba8d3bb259ce83724781203f392589912d860ff5",
        "timestamp": "0x16a9b2f990e",
        "totalDifficulty": "0x21c40000",
        "transactions": [],
        "transactionsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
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
transactionsRoot : 区块交易总哈希
uncles json      : 区块叔块
```

### 通过交易哈希查询交易信息
* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionByHash","params":["0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"],"id":17}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByHash","params":["0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"],"id":17}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名，如：brc_getTransactionByHash
params : 数组结构，参数列表
         > 数组下标0：交易hash，默认只有一个参数
```

* 返回结果
```json
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "blockHash": "0xaa9a02874f43068df8bb38172431c602c4a40bd33ba688ecf24319088215c6db",
        "blockNumber": "0x5",
        "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "gas": "0x13880",
        "gasPrice": "0x13880",
        "hash": "0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6",
        "input": "0xefaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b50101",
        "nonce": "0x0",
        "to": "0x00000000000000000000000000000000766f7465",
        "transactionIndex": "0x0",
        "value": "0x1388"
    }
}
```
#### 参数说明
```
blockHash        : 区块哈希
blockNumber      : 区块高度
from             : 交易发起人
hash             : 交易哈希
input            : 序列化后的值
nonce            : 交易记录数
to               : 交易接收人
transactionIndex : 区块中的交易序号
```
## 反序列化交易
#### 请求
```
{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"],"id":1}
```

#### 示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"],"id":1}' http://10.0.0.41:18545
```

#### 提交参数
| 参数名 |  是否必填 | 类型  | 示例  | 说明  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  是 | string  | "brc_inspectTransaction"  | 方法名  |
|  params | 是|  array |  见以下示例 |  参数列表 |

#### param参数说明
|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|是|string|"0xf895808301..."|交易序列化过后的数据|

#### 返回参数
|参数名|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|data|是|string|"0xefaeed02940426..."|data字段序列化后的数据|
|from|是|string|"0x042610e447c94ff0824b7aa89fab123930edc805"|交易发起人|
|hash|是|string|"0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"|交易哈希|
|nonce|是|string|"0x0"|交易记录数|
|r|是|string|"0xe3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040ada"|交易签名数据|
|s|是|string|"0x710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"|交易签名数据|
|sighash|是|string|"0x9a53fa00b03af83b727e1d42f2e3b23782d7354cf1aa3a4e218f215d29127df3"|交易签名数据|
|v|是|string|"0x1"|交易签名数据|
|to|是|string|"0x00000000000000000000000000000000766f7465"|交易接收人|


#### 返回实例
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "data": "0xefaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b50101",
        "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "gas": "0x13880",
        "gasPrice": "0x13880",
        "hash": "0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6",
        "nonce": "0x0",
        "r": "0xe3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040ada",
        "s": "0x710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998",
        "sighash": "0x9a53fa00b03af83b727e1d42f2e3b23782d7354cf1aa3a4e218f215d29127df3",
        "to": "0x00000000000000000000000000000000766f7465",
        "v": "0x1",
        "value": "0x1388"
    }
}
```

## 交易接口
#### 请求
```
{"jsonrpc":"2.0","method":"brc_sendRawTransaction","params":["0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"],"id":1}
```

#### 示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_sendRawTransaction","params":["0xf8958083013880830138809400000000000000000000000000000000766f7465821388b0efaeed0294042610e447c94ff0824b7aa89fab123930edc80594482e491c48d6f6138b181318faa191f71054d0b501011ca0e3505213f8ee07b32de96c883eb0409cd2f3b189ebd956e1c1c1a87085040adaa0710a5bce4733c1b2064e8617108b32e70c0b129ce807084673814789952c6998"],"id":1}' http://10.0.0.41:18545
```

#### 提交参数
| 参数名 |  是否必填 | 类型  | 示例  | 说明  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  是 | string  | "brc_sendRawTransaction"  | 方法名  |
|  params | 是|  array |  见以下示例 |  参数列表 |

#### param参数说明
|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|是|string|"0xf895808301..."|交易序列化过后的数据|

#### 返回参数
|参数名|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|result|是|string|"0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6..."|返回交易哈希|

#### 返回实例
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0x81b1330f20e04485a5a0a313533e6fbdf39f1cdb8284d2f19a577bf18b2edaa6"
}
```

## 获取交易凭证
#### 请求：
```
{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"],"id":1}
```

#### 示例
`curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"],"id":1}' http://10.0.0.41:18545`

#### 提交参数
| 参数名 |  是否必填 | 类型  | 示例  | 说明  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  是 | string  | "brc_getTransactionReceipt"  | 方法名  |
|  params | 是  |  array |  见以下示例 |  参数列表 |

#### params参数说明
|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|是|string|"0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"|交易hash|

#### 返回参数
|  参数名 |  是否必填 | 类型  | 示例  | 说明  |
|------------|------------|------------|------------|------------|
|result|是|json-object|{}|交易凭证数据|
#### 返回示例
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
		"stateRoot": "0xa34fc2b8e86f5ae37d66c3cc775fe9fe0891a8a557c4d92dc32f7f20f3e0e131"(可选字段),
                "status": "1"(可选字段),
		"to": "0xffff19f5ada6a28821ce0ed74c605c8c086ceb35",
		"transactionHash": "0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954",
		"transactionIndex": 0
	}
}
```