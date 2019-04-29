## 获取nonce
请求：
`{"jsonrpc":"2.0","id":16,"method":"brc_getTransactionCount","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}`

## 示例
`curl -d '{"jsonrpc":"2.0","id":16,"method":"brc_getTransactionCount","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://10.0.0.41:18545`

## 提交参数
| 参数名 |  是否必填 | 类型  | 示例  | 说明  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  是 | string  | "brc_getTransactionCount"  | 方法名  |
|  params | 是  |  array |  见以下示例 |  参数列表 |

## params参数说明
|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|是|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|账户地址|
|1|是|string|"latest"|最近的nonce值|

## 返回参数
|  参数名 |  是否必填 | 类型  | 示例  | 说明  |
|------------|------------|------------|------------|------------|
|result|是|string|"0x2"|十六进制的nonce|
## 返回示例
```json
{
	"id": 16,
	"jsonrpc": "2.0",
	"result": "0x2"
}
```