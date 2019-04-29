## 查询所有竞选人和对应票数
请求：
`{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}`

## 示例
`curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://10.0.0.41:18545`

## 提交参数
| 参数名 |  是否必填 | 类型  | 示例  | 说明  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  是 | string  | "brc_getVoted"  | 方法名  |
|  params | 是  |  array |  见以下示例 |  参数列表 |

## params参数说明
|数组下标|是否必填|类型|示例|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|是|string|“0xffe917db507e44e0a050227708f6af7ecf21790c”|账户地址|
|1|是|string|"latest"|区块高度 lastest表示最新|

## 返回参数
|  参数名 |  是否必填 | 类型  | 示例  | 说明  |
|------------|------------|------------|------------|------------|
|result|是|json-object array|见以下示例|地址对应票数|

|  参数名 |  是否必填 | 类型  | 示例  | 说明  |
|------------|------------|------------|------------|------------|
|addrsss|是|string|"0x042610e447c94ff0824b7aa89fab123930edc805"|地址|
|voted_num|是|string|"0x11"|票数|
## 返回示例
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