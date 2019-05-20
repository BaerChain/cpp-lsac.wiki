## 提交转账交易
请求：
```
{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}
```
### 注：在所有交易前必须先解锁转出账户

## 示例
```
curl -d '{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}' http://10.0.0.41:18545
```

## 提交参数
| 参数名 |  是否必填 | 类型  | 示例  | 说明  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  是 | string  | "brc_sendRawTransaction"  | 方法名  |
|  params | 是  |  array |  见以下示例 |  参数列表 |

## params参数说明
|参数名|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|是|string|“0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060”|签名交易的raw值|

## 返回参数
|  参数名 |  是否必填 | 类型  | 示例  | 说明  |
|------------|------------|------------|------------|------------|
|result|是|string|"0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3"|交易hash|


## 返回示例
```json
{
    "id": 12,
	"jsonrpc": "2.0",
	"result": "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3"
}
```

## 被签名交易json说明
### 关于投票
#### 请求
```json
{
	"from": "e523e7c59a0725afd08bc9751c89eed6f8e16dec",
	"to": "0x00000000000000000000000000000000766f7465",
	"value": "0x1388",
	"data": [{
		"m_type": 1,
		"m_from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"m_to": "0x4eb60bfab454b5aaece4e8759e62ed36266fde39",
		"m_vote_type": 1,
		"m_vote_numbers": "0x1a3d88"
	}],
	"nonce": "0x1388",
	"gas": "0x1388",
	"gasPrice": "0x1388"
}
```
#### params参数说明
|参数名|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|from|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|转出账户|
|to|是|string|"0x00000000000000000000000000000000766f7465"|调用必须填这个地址|
|data|是|string|见以下示例|投票交易数据|
|value|是|string|"0x1"|操作数量|
|nonce|是|string|"0x0"|nonce值|
|gas|是|string|"21000"|预估gas|
|gasPrice|是|string|"0x4a817c800"|gas单价|

#### data参数说明
|参数名|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|m_type|是|int|1|操作行为：1 投票; 2 brc转账; 3 挂单 ; 4 撤单|
|m_from|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|投票账户|
|m_to|是|string|"0xffff19f5ada6a28821ce0ed74c605c8c086ceb35"|转入账户|
|m_vote_type|是|int|1|投票交易类型(1：买票 2:买票 3：申请成为竞选人 4：撤销成为竞选人 5：投票 6：取消投票)|
|m_vote_numbers|是|string|"0x1a3d88"|票数|


### 关于转账
```
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0x1388",
		"data":[
			{
				"type":2,
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":1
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
|参数名|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|from|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|转出账户|
|to|是|string|"0x00000000000000000000000000000000766f7465"|调用必须填这个地址|
|data|是|string|见以下示例|投票交易数据|
|value|是|string|"0x1"|操作数量|
|nonce|是|string|"0x0"|nonce值|
|gas|是|string|"21000"|预估gas|
|gasPrice|是|string|"0x4a817c800"|gas单价|

#### data参数说明
|参数名|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|m_type|是|int|1|操作行为：1 投票; 2 brc转账; 3 挂单 ; 4 撤单|
|m_from|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|转出账户|
|m_to|是|string|"0xffff19f5ada6a28821ce0ed74c605c8c086ceb35"|转入账户|
|m_transcation_type|是|int|1|投票交易类型(1：转账)|
|m_transcation_numbers|是|string|"0x1a3d88"|转账数量|

### 关于交易所
```json
{
	"from": "0x4eb60bfab454b5aaece4e8759e62ed36266fde39",
	"to": "0x00000000000000000000000000000000766f7465",
	"value": "0x1",
	"data": [{
		"type": 1,
		"m_from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"m_type":1,
		"m_token_type":0,
		"m_buy_type":1,
		"m_num":"0xacd3b0",
		"m_price":"0xa87783db",
		"m_hash":"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"
	}],
	"nonce": "0x0",
	"gas": "21000",
	"gasPrice": "0x4a817c800"
}
```
#### params参数说明

|参数名|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|from|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|转出账户|
|to|是|string|"0x00000000000000000000000000000000766f7465"|调用必须填这个地址|
|data|是|json-object array|见以下示例|投票交易数据|
|value|是|string|"0x1"|操作数量|
|nonce|是|string|"0x0"|nonce值|
|gas|是|string|"21000"|预估gas|
|gasPrice|是|string|"0x4a817c800"|gas单价|


|参数名|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|type|是|int|1|操作行为：1 投票; 2 brc转账; 3 挂单 ; 4 撤单|
|m_from|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|操作账户|
|m_type|是|int|1|执行操作：1 卖; 2 买 |
|m_token_type|是|int|1|操作对象：0 brc； 1 cookie |
|m_buy_type|是|int|1|操作类型：0 市价 1限价 注：当为1时，m_num和m_price不能为0；当为0时，m_num为0，m_pirce不为0|
|m_num|是|string|"0xacd3b0"|数量|
|m_price|是|string|"0xa87783db"|单价|
|m_hash|是|string|"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"|交易hash 注：撤单只有这个字段和type字段|