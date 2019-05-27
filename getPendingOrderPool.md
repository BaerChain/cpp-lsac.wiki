### 获取还在撮合池里的订单
* 请求
```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["1", "0", "10"],"id":1}
```

* 指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["buy", "BRC", "10"],"id":1}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名，如：brc_getPendingOrderPool 
params : 数组结构，参数列表 
         > 数组下标0 : 买卖类型 buy 或 sell(本例为buy)
         > 币种类型 BRC 或 FUEL(本例为BRC)
         > 数据量,默认为10
```

### 返回参数
* 返回结果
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

* 参数说明
```
result           : json-object array,交易数组
Address          : 挂单地址
Hash             : 等待撮合的交易hash 
price            : 单价
token_amount     : 数量
source_amount    : 已成交数量
create_time      : 等待撮合交易发起的时间戳
order_type       : 买卖类型 buy、sell
order_token_type : 币种 FUEL、BRC
```