## 获取合约函数执行信息
```
功能：获取合约函数的返回值
```
### 请求参数：
```
from     : 调用者地址
to       : 合约地址
gas      : [可选]为事务执行提供的 gas 整数。
gasPrice : [可选]用于每一个支付 gas 的 gasPrice 整数
value    : [可选]与此事务一起发送的值的整数
data     : 方法签名和编码参数的哈希值(即input的值)
BLOCK PARAMETER 整数块编号，或字符串“latest”，“earliest”或“pending”
```
### curl请求示例：
```
 curl -X POST --data '{"jsonrpc":"2.0","method":"brc_call","params":[{"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec","to":"0x6b1845bd326c105e6109bdbfddd3c0d8e42b3aa0","data":"0xa546addb0000000000000000000000000000000000000000000000000000000000000001"}, "latest"],"id":1}' http://127.0.0.1:8081
```
### 返回的 JSON 示例(result:合约函数的返回结果)：
```
{
    "id":1,
    "jsonrpc":"2.0",
    "result":"0x0000000000000000000000000000000000000000000000000000000000003039"
}
```


