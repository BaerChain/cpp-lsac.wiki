
### brc_blockNumber : 获取区块高度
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