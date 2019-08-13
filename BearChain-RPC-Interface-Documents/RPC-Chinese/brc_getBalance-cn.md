### brc_getBalance : 获取账户信息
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
				> vote_num  	: 记录给被投票者投的票数
```

