## 获取指定地址的撮合交易
请求：
`{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}`

## 示例
`curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}' http://10.0.0.41:18545`

## 提交参数
| 参数名 |  是否必填 | 类型  | 示例  | 说明  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  是 | string  | "brc_getPendingOrderPoolForAddr"  | 方法名  |
|  params | 是  |  array |  见以下示例 |  参数列表 |

## params参数说明
|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|地址|
|1|是|string|"10"|数据量|
|2|是|string|"-1"|区块高度 -1表示最新|

## 返回参数
|  参数名 |  是否必填 | 类型  | 示例  | 说明  |
|------------|------------|------------|------------|------------|
|result|是|json-object array|见以下实例|交易数组|

## params参数说明
|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|Address|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|挂单地址|
|Hash|是|string|"0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1"|等待撮合的交易hash|
|price|是|string|"2"|单价|
|token_amount|是|string|"2"|数量|
|source_amount|是|string|"1"|已成交数量|
|create_time|是|string|"0x16a3a263a71"|等待撮合交易发起的时间戳|
|order_type|是|string|"buy"|买卖类型 buy sell|
|order_token_type|是|string|"FUEL"|币种 FUEL BRC|
## 返回示例
```json
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"Address": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"Hash": "0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1",
		"price": "2",
		"token_amount": "2",
		"source_amount": "1",
		"create_time": "0x16a3a263a71",
		"order_type": "buy",
		"order_token_type": "FUEL",
		"order_buy_type": "only_price"
	}, {
		"Address": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"Hash": "0xefe9b8dfb1fab6608243b14c38458ae5d35eaa1bebc7419c0411b98e704e4ac1",
		"price": "2",
		"token_amount": "2",
		"source_amount": "1",
		"create_time": "0x16a3a263a71",
		"order_type": "buy",
		"order_token_type": "FUEL",
		"order_buy_type": "only_price"
	}]
}
```