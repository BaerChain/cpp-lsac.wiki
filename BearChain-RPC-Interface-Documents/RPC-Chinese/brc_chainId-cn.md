### brc_chainId : 获取链ID
* 请求
```
{"jsonrpc":"2.0","id":20,"method":"brc_chainId","params":[]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":20,"method":"brc_chainId","params":[]}' http://10.0.0.41:18545
```
* 参数说明
```
method : 方法名, 如：brc_chainId
params : 数组结构，默认为空
```
* 返回示例
```json
{
	"id": 20,
	"jsonrpc": "2.0",
	"result": "0x23"
}
```
* 参数说明
```
result : 表示的链ID，十六进制
```