### 获取指定地址的撮合交易
* 请求
```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}
```
*  指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "-1"],"id":1}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名，如：brc_getPendingOrderPoolForAddr
params : 数组结构，参数列表
         > 数组下标0，查询的地址
         > 数组下标1，数据量，默认为10
         > 区块高度,-1表示最新
```
### 返回结果
* 返回示例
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
```
result           : json-object array,交易数组
Address          : 挂单地址
Hash             : 等待撮合的交易hash
price            : 单价
token_amount     : 数量
source_amount    : 已成交数量
create_time      : 等待撮合交易发起的时间戳
order_type       : 买卖类型 buy、sell
order_token_type : 币种类型，FUEL、BRC
```