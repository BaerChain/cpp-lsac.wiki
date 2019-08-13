### brc_getVoted : 查询所有竞选人和对应票数
* 请求
```
{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://10.0.0.41:18545
```

* 参数说明
```
method : 方法名，如：brc_getVoted
params : 数组结构，参数列表 
         > 数组下标0 : 账户地址
         > 数组下标1 : 区块情况（可传入值为:latest,earliest,pending),默认传latest,表示最新区块
```

* 返回结果
```json
{
  "id": 9,
  "jsonrpc": "2.0",
  "result": {
    "total_voted_num": "0x2",
    "vote": [{
      "address": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
      "voted_num": "0x2"
    }]
  }
}
```
* 参数说明
```
result          : json-object array, 地址对应票数
total_voted_num : 总投出票数
vote            : 投票数组，显示给哪些地址投票信息
                  > address   : 被投票的地址 
                  > voted_num : 被投票的数量
```


