## BearChain合约部署流程
### 部署合约前准备
#### 按照如下示例，完成部署合约和执行合约的JSON文件：
* 参数解析
```
from  : [40个字节] 部署合约时为合约部署者地址，执行合约时为调用合约者的地址
to    : [40个字节] 部署合约时填0或者空，执行合约时为合约地址
value : 忽略值，部署和执行合约时均为0
data  : 数组结构
        > type : 数值为5表示部署合约，数值为6表示调用合约
        > contract :  方法签名和编码参数的哈希值，即部署合约和执行合约时的input的内容
nonce : 每次部署和执行合约后需要+1

```

* 部署合约Json文件deploy_data.json：
```json
{
  "source": [
    {
      "from": "e523e7c59a0725afd08bc9751c89eed6f8e16dec", 
      "to": "0x0000000000000000000000000000000000000000",
      "value": "0",//忽略
      "data": [
        {
          "type": 5, //5 表示部署合约
          "contract":"编译合约生成bin文件的"object"数据"
        }
      ],
      "nonce": "0x00",
      "gas": "0x138800",
      "gasPrice": "0x1388"
    }
  ],
  "keys": [
    "8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4qsdxcfgZba"//交易签名私钥
  ]
}
```
* [编辑合约](http://remix.ethereum.org)，在在线编辑器上编辑好合约并完成部署，；
* 组装签名Json,通过钱包发送交易：
```
 发送签名交易指令,示例：
./cmdWallet -j ./ex_data.json -s 106.15.224.246:8081
```

### 执行步骤：
#### 部署合约

* 编译命令：
```
cd cpp-lsac/build
make cmdWallwt
```
* 启动链
* 进入build/wallet/cmdWallet (上述deploy_data.json及下述exec_data.json需要放在此目录下)
* 指令：
`./cmdWallet -j ./deploy_data.json -s 106.15.224.246:8081`

* 结果：
`{"id":1,"jsonrpc":"2.0","result":"0xd064aa688213a2a394e8141bb7bc498e1f88c5013de020d12c635e3d35d7875c"}`

#### 用上述中得到的交易hash:"0xd064aa688213a2a394e8141bb7bc498e1f88c5013de020d12c635e3d35d7875c" 查询result
* 指令：
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0xd064aa688213a2a394e8141bb7bc498e1f88c5013de020d12c635e3d35d7875c"],"id":17}' http://106.15.224.246:8091
```
* 结果：
```
{"id":17,"jsonrpc":"2.0","result":{"blockHash":"0xe35ec1bbc4adb1f3f6d1e6dab4b7f9fb5bac815c9ebecea7e3eb90affd86fbb5","blockNumber":461,"contractAddress":"**0x1b8004ef9a5dfb83b46b70b83eac577626f1d402**","cumulativeGasUsed":"0x2d3e7","from":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","gasUsed":"0x2d3e7","logs":[],"logsBloom":"000","status":"1","to":"0x0000000000000000000000000000000000000000","transactionHash":"0xd064aa688213a2a394e8141bb7bc498e1f88c5013de020d12c635e3d35d7875c","transactionIndex":0}}
```
#### 将得到的合约地址"0x1b8004ef9a5dfb83b46b70b83eac577626f1d402",用于设置执行合约的to字段。

```
调用合约Json文件exec_data.json：
{
  "source": [
    {
      "from": "e523e7c59a0725afd0812345679eed6f8e16ded",
      "to": "0x1b8004ef9a5dfb83b46b70b83eac577626f1d402",
      "value": "0",
      "data": [
        {
          "type": 6, // 6 表示调用合约
          "contract":"0x6ee77baa" // 执行合约参数的bytes数据
        }
      ],
      "nonce": "0x1",
      "gas": "0x138800",
      "gasPrice": "0x13880"
    }
  ],
  "keys": [
    "8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4qsdxcfgZba" //交易签名私钥
  ]
}
```
#### 发送执行合约指令：
`./cmdWallet -j ./exec_data.json -s 106.15.224.246:8081`
