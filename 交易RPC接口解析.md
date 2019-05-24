## 提交转账交易
请求：
```
{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}
```
#### 注：在所有交易前必须先解锁转出账户

#### 指令示例
```
curl -d '{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}' http://10.0.0.41:18545
```
#### 指令参数说明
```
"method" : [必填] 方法名，如：brc_sendRawTransaction
"params" : [必填] 参数列表，如：①
```

* ①签名交易的raw值,string类型，如下：
```
"0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"
```

#### 返回示例
```json
{
    "id": 12,
	"jsonrpc": "2.0",
	"result": "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3"
}
```
#### 返回参数说明
```
"result" : "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3" 交易hash
```
## 被签名交易json说明
### 关于投票(vote)
#### 请求Json文件(vote_data.json)
```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0x1388",
		"data":[
			{
				"type":1,
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"m_to":"0x4eb60bfab454b5aaece4e8759e62ed36266fde39",
				"m_vote_type":5,
				"m_vote_numbers":1
			}
		],
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```
#### params参数说明
```
from     : 投票账户地址(随m_vote_type改变)
to       : 固定地址，不能更改
data     : 投票交易数据，数组结构
           > type           : 类型固定为1，表示投票
           > m_from         : 投票账户地址
           > m_to           : 被投票账户地址
           > m_vote_type    : (1)投票交易类型(1：买票 2:卖票 3：申请成为竞选人 4：撤销成为竞选人 5：投票 6：取消投票)
                              (2)本例类型为5，如选择1、2、3、4、6则m_from和m_to地址为同一地址
                              (3)注意：投票操作前需要进行(1:买票操作)；被投票的地址需要进行(3:申请成为竞选人)
           > m_vote_numbers : 票数
value    : 默认为0
nonce    : nonce值,每次执行后+1
gas      : 为交易执行提供的 gas 整数
gasPrice : 用于每一个支付 gas 的 gasPrice 整数
keys     : from地址的私钥     
```

### 关于转账交易3种json文件
#### 方式1：请求Json文件(transfer1_data.json)
```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":2,
				"m_from":"",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x1"
			}
		],
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```

#### params参数说明
```
from     : 转出账户地址
to       : 固定地址，不能更改
value    : 默认为0
data     : 转账交易数据，数组结构
           > type                  : 类型固定为2，表示转账交易
           > m_from                : 默认为空
           > m_to                  : 接受转账的地址
           > m_transcation_type    : 默认为1，表示转账
           > m_transcation_numbers : 转账的数量,默认为16进制
nonce    : nonce值,每次执行后+1
gas      : 为交易执行提供的 gas 整数
gasPrice : 用于每一个支付 gas 的 gasPrice 整数
keys     : from地址的私钥 
```

#### 方法2：请求Json文件(transfer2_data.json)
```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"042610e447c94ff0824b7aa89fab123930edc805",
		"value":"0x8",
		"data":[],
		"nonce":"0x1",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```

#### params参数说明
```
from     : 转出账户地址
to       : 接受转账的地址
value    : 转账金额，为16进制
data     : 转账交易数据，此方法为空
nonce    : nonce值,每次执行后+1
gas      : 为交易执行提供的 gas 整数
gasPrice : 用于每一个支付 gas 的 gasPrice 整数
keys     : from地址的私钥 
```

#### 方法3：批量交易，请求Json文件(transfer3_data.json)
```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":2,
				"m_from":"",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x1"
			},
			{
				"type":2,
				"m_from":"",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x1"
			}
		],
		"nonce":"0x2",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```
#### params参数说明
```
同方式1参数说明，只是data中可包含多笔交易数据
```

### 关于交易所
#### 挂单交易，请求Json文件(pending_data.json)

```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":3,
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"m_type":1,
				"m_token_type":1,
				"m_buy_type":1,
				"m_num":"0x1",
				"m_price":"0x2"
			}
		],
		"nonce":"0x00",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```

#### params参数说明
```
from     ：挂单地址
to       ：固定地址，不能更改
data     : 挂单详细数据 
           > type         : 类型固定为3，表示挂单交易
           > m_from       : 挂单地址
           > m_type       : 买卖类型(1 : 卖，2 : 买)
                            注：当m_type为1时，m_price必须为0
           > m_token_type : 币种类型(0 : BRC, 1 : cookie)
           > m_buy_type   : 价格类型(0 : 市价, 1 : 限价) 
                            注 : (1)当m_buy_type为1时，m_num和m_price不能为0；
                                 (2)当m_buy_type为0时，m_num不为0，m_pirce为0
                                 (3)以市价挂单时(即m_buy_type为0时)，交易池中需要有能将其戳和成功的对应的单，否则，校检不能通过，导致不能挂单
           > m_num        : 买、卖的数量(即BRC或cookie) 
           > m_price      : 当m_buy_type为1时，为买、卖每个BRC或cookie的单价
                            当m_buy_type为0时，为买、卖BRC或者cookie的总价
value    : 默认为0
nonce    : nonce值,每次执行后+1
gas      : 为交易执行提供的 gas 整数
gasPrice : 用于每一个支付 gas 的 gasPrice 整数
keys     : 挂单地址私钥
```

#### 撤单交易, 请求Json文件(cancel_data.json)

```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":4,
		                "m_hash":"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"
			}
		],
		"nonce":"0x00",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```
#### params参数说明
```
from     ：撤单地址
to       ：固定地址，不能更改
data     : 撤单数据 
           > type   : 类型固定为4，表示撤单交易
           > m_hash : 被撤销单的hash值，通过hash值找到所挂的单，然后撤销挂单
value    : 默认为0
nonce    : nonce值,每次执行后+1
gas      : 为交易执行提供的 gas 整数
gasPrice : 用于每一个支付 gas 的 gasPrice 整数
keys     : 撤单地址私钥
```

## 投票交易、转账交易、挂单交易、撤单交易执行指令及查询
### 投票交易
#### 执行指令示例：
> 根据实际情况分别执行：(1：买票 2:卖票 3：申请成为竞选人 4：撤销成为竞选人 5：投票 6：取消投票)
> 指令示例：
```
./cmdWallet -j ./vote_data.json -s 10.0.6.122:33050
```
#### 若执行1：买10票
* 查询指令
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["6e8c3d142894db1e06a026497f6b506c49069908","-1"]}' 10.0.6.122:33050
```
* 查询结果
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0x6e8c3d142894db1e06a026497f6b506c49069908","BRC":"0x1dfc3c700884a60c3ffffce","BlockReward":[{"blockNum":"0x8","rewardNum":"0x73b3240"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0x17fcfd266d36eb35c4cdc0","ballot":"0xa","nonce":"0x1","poll":"0x0","vote":null}}
```
> "ballot":"0xa",表示票数为10，买票成功；如果没有进行买票操作，则为0

#### 若执行2：卖出1票
* 查询结果
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0x6e8c3d142894db1e06a026497f6b506c49069908","BRC":"0x1dfc3c700884a60c3ffffd3","BlockReward":[{"blockNum":"0x48","rewardNum":"0x73b3240"},{"blockNum":"0x8","rewardNum":"0x73b3240"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0x17fcfd266d36eb2e899b80","ballot":"0x9","nonce":"0x2","poll":"0x0","vote":null}}
```
> "ballot":"0x9",表示票数为9，卖出1票

#### 若执行3：申请成为候选人(申请地址为：0xe523e7c59a0725afd08bc9751c89eed6f8e16dec)
* 查询示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getElector","params":["-1"]}' 10.0.6.122:33050
```
* 查询结果
```
{"id":9,"jsonrpc":"2.0","result":{"electors":[{"address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","vote_num":"0x0"}]}}
```
> electors为数组结构，显示成为候选人的地址，本例0xe523e7c59a0725afd08bc9751c89eed6f8e16dec申请成功成为候选人，如果有其它地址申请成功成为候选人，则都会包含在electors中

#### 若执行5：投票5票
* 查询指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["6e8c3d142894db1e06a026497f6b506c49069908","-1"]}' 10.0.6.122:33050
```
* 查询结果
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0x6e8c3d142894db1e06a026497f6b506c49069908","BRC":"0x1dfc3c700884a60c3ffffd3","BlockReward":[{"blockNum":"0x5e","rewardNum":"0x73b3240"},{"blockNum":"0x48","rewardNum":"0x73b3240"},{"blockNum":"0x8","rewardNum":"0x73b3240"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0x17fcfd266d36eb274e6940","ballot":"0x4","nonce":"0x3","poll":"0x0","vote":[{"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","vote_num":"0x5"}]}}
```
> 地址"Address":"0x6e8c3d142894db1e06a026497f6b506c49069908" 给

> 地址 "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec" 

> 投票5票:"vote_num":"0x5"
* 查询0xe523e7c59a0725afd08bc9751c89eed6f8e16dec得票情况
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.6.122:33050
```
* 查询结果
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","BRC":"0x1dfc3c700884a60c4000000","BlockReward":[{"blockNum":"0x1a4","rewardNum":"0x73b3240"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0x17fcfd266d36eb35c4cdc0","ballot":"0x0","nonce":"0x1","poll":"0x5","vote":null}}
```
> 可以看到地址0xe523e7c59a0725afd08bc9751c89eed6f8e16dec已得到5票投票："poll":"0x5"

#### 若执行6：取消投票1票
* 查询指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.6.122:33050
```
* 查询结果
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","BRC":"0x1dfc3c700884a60c4000000","BlockReward":[{"blockNum":"0x237","rewardNum":"0x73b3240"},{"blockNum":"0x1a4","rewardNum":"0x73b3240"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0x17fcfd266d36eb35c4cdc0","ballot":"0x0","nonce":"0x1","poll":"0x4","vote":null}}
```
> 此时地址：0xe523e7c59a0725afd08bc9751c89eed6f8e16dec的得票数为4票："poll":"0x4"，表明投票人撤销了1张投票


#### 若执行4：撤销成为候选人(0xe523e7c59a0725afd08bc9751c89eed6f8e16dec)
* 查询指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getElector","params":["-1"]}' 10.0.6.122:33050
```
> 可得electors中不存在地址0xe523e7c59a0725afd08bc9751c89eed6f8e16dec


### 转账交易
#### 转账示例
* 转账前查询
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["e523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.0.41:36100
```
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["042610e447c94ff0824b7aa89fab123930edc805","-1"]}' 10.0.0.41:36100
```
* 查询结果
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","BRC":"0x1f711def073e900000","FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0xa4d88ddd94000","ballot":"0x0","nonce":"0x0","poll":"0x0","vote":null}}
```
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0x042610e447c94ff0824b7aa89fab123930edc805","BRC":"0x1f711def073e900000","FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0xa4d88ddd94000","ballot":"0x0","nonce":"0x0","poll":"0x0","vote":null}}
```
> 地址：0xe523e7c59a0725afd08bc9751c89eed6f8e16dec的BRC数量为"BRC":"0x1f711def073e900000"

> 地址：0x042610e447c94ff0824b7aa89fab123930edc805的BRC数量为"BRC":"0x1f711def073e900000"

#### 测试转账1BRC
* 执行指令示例(3种方法指令相同)
```
../cmdWallet -j ./1_transfer_data.json -s 10.0.0.41:36100
```
* 查询结果
```
{"id":1,"jsonrpc":"2.0","result":"0x3d55b1004e779b7533aaa6c06835538ff1ad9b0701f5531a322f9903acea1b08"}
```
> 表示转账成功

#### 查询转账结果
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","BRC":"0x1f711def073e8fffff","BlockReward":[{"blockNum":"0x134","rewardNum":"0x6d98a40"},{"blockNum":"0x114","rewardNum":"0x6d98a40"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0xa4d88d6ffb5c0","ballot":"0x0","nonce":"0x1","poll":"0x0","vote":null}}
```
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0x042610e447c94ff0824b7aa89fab123930edc805","BRC":"0x1f711def073e900001","FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0xa4d88ddd94000","ballot":"0x0","nonce":"0x0","poll":"0x0","vote":null}}
```
> 地址：0xe523e7c59a0725afd08bc9751c89eed6f8e16dec的BRC数量为"BRC":"0x1f711def073e8fffff",减少1BRC,

> 地址：0x042610e447c94ff0824b7aa89fab123930edc805的BRC数量为"BRC":"0x1f711def073e900001",增加1BRC,

> 表明转账成功

### 关于交易所挂单说明
* 相关说明和指令请参照

[Editing BaerChain撮合系统RPC接口](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain撮合系统RPC接口/_edit)
