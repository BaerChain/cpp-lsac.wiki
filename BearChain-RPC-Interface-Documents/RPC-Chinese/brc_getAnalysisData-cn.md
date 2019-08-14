### 解析序列化数据 : brc_getAnalysisData
* 请求
```
'{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}'
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}' http://10.0.0.41:18545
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
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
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
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0x042610e447c94ff0824b7aa89fab123930edc805",
		"transcation_numbers": "0x10000",
		"transcation_type": "0x2",
		"type": "0x2"
	}, {
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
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
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"num": "0x2710",
		"pendingorder_type": "0x1",
		"price": "0x2710",
		"token_type": "0x1",
		"type": "0x3"
	}]
}
```

* 如果是vote交易
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"type": "0x1",
		"vote_numbers": "0xa",
		"vote_type": "0x1"
	}]
}
```

* 如果传入的数据的不正确(包括部署合约和执行合约均不解析),则会返回以下错误
```
{
	"error": {
		"code": 0,
		"data": null,
		"message": "Invalid data format!"
	},
	"id": 1,
	"jsonrpc": "2.0"
}
```

