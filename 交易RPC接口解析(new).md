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

| 参数名 |  是否必填 | 类型  | 示例  | 说明  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  是 | string  | "brc_sendRawTransaction"  | 方法名  |
|  params | 是  |  array |  见以下示例 ①|  参数列表 |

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
|  参数名 |  是否必填 | 类型  | 示例  | 说明  |
|------------|------------|------------|------------|------------|
|result|是|string|"0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3"|交易hash|

## 被签名交易json说明
### 关于投票(vote)
#### 请求Json文件(vote_data.json)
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
```
from     : 转账账户地址
to       : 固定地址，不能更改
data     : 投票交易数据
           > m_type         : 操作行为(1: 投票; 2: brc转账; 3: 挂单 ; 4: 撤单)
           > m_from         : 投票账户地址
           > m_to           : 被投票账户地址
           > m_vote_type    : 投票交易类型(1：买票 2:卖票 3：申请成为竞选人 4：撤销成为竞选人 5：投票 6：取消投票)
           > m_vote_numbers : m_from 给 m_to 投票的票数
value    : 操作数量
nonce    : nonce值
gas      : 预估gas
gasPrice : gas单价
```



