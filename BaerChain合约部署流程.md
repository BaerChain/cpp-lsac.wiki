## BearChain合约部署流程
### 部署合约前准备
#### 按照如下示例，完成部署合约和执行合约的JSON文件：
* 参数解析
```
from     : [40个字节] 部署合约时为合约部署者地址，执行合约时为调用合约者的地址
to       : [40个字节] 部署合约时填0或者空，执行合约时为合约地址
value    : 忽略值，部署和执行合约时均为0
data     : 数组结构
           > type : 数值为5表示部署合约，数值为6表示调用合约
           > contract :  方法签名和编码参数的哈希值，即部署合约和执行合约时的input的内容
nonce    : 每次部署和执行合约后需要+1
gas      : 为交易执行提供的 gas 整数
gasPrice ：用于每一个支付 gas 的 gasPrice 整数
keys     ：交易签名的私钥，即部署合约时为部署合约者私钥，调用合约时为调用合约者私钥
```

* 部署合约Json文件de_data.json：
```json
{
  "source": [
    {
      "from": "e523e7c59a0725afd08bc9751c89eed6f8e16dec", 
      "to": "0x0000000000000000000000000000000000000000",
      "value": "0",
      "data": [
        {
          "type": 5, 
          "contract":"0x608060405234801561001057600080fd5b50336000806101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff160217905550600a6001819055506103e860028190555061019b806100716000396000f300608060405260043610610057576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff1680638da5cb5b1461005c578063ae28f1ed146100b3578063efcfe81a146100de575b600080fd5b34801561006857600080fd5b506100716100f5565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200191505060405180910390f35b3480156100bf57600080fd5b506100c861011a565b6040518082815260200191505060405180910390f35b3480156100ea57600080fd5b506100f3610124565b005b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b6000600254905090565b600160008154600101919050819055507f8fdf6ae92aea1ef806935daa8763c1fdeeb79e0e82fb9c903dde9b215c99180f6001546040518082815260200191505060405180910390a15600a165627a7a72305820e45e4b8d517ad481f830732b42d85a6398c77129957a3a476ff8c5a74061a0e30029"
        }
      ],
      "nonce": "0x00",
      "gas": "0x138800",
      "gasPrice": "0x1388"
    }
  ],
  "keys": [
    "8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
  ]
}
```
* 调用合约Json文件ex_data.json：
```json
{
  "source": [
    {
      "from": "e523e7c59a0725afd0812345679eed6f8e16ded",
      "to": "0x2a2f859f2b7d9615e8d72430726310d88a7a07d4",
      "value": "0",
      "data": [
        {
          "type": 6,
          "contract":"0xefcfe81a"
        }
      ],
      "nonce": "0x1",
      "gas": "0x138800",
      "gasPrice": "0x13880"
    }
  ],
  "keys": [
    "8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
  ]
}
```
* 将de_data.json和ex_data.json文件放在可执行文件cmdWallet文件同目录下

### 部署合约和执行合约方法
#### 部署合约
* [编辑合约](http://remix.ethereum.org)，在在线编辑器上编辑好合约；
* 部署编译好的合约，复制input的内容并替换上述de_data.json文件中contract的内容；
* 编译钱包命令：
```
cd cpp-lsac/build
make cmdWallwt
```
#### 执行钱包
* 进入build/wallet/cmdWallet (上述deploy_data.json及下述exec_data.json需要放在此目录下)
* 输入指令示例(地址和端口请按照实际输入)：
```
./cmdWallet -j ./de_data.json -s 10.0.6.122:33050
```
* 结果：
```
{"id":1,"jsonrpc":"2.0","result":"0xe5924bb08cb77290feeae43d3f6d3a96914e387400063d199d218778e2156dbb"}
```
#### 查询部署合约结果
* 用上述中得到的交易hash:"0xe5924bb08cb77290feeae43d3f6d3a96914e387400063d199d218778e2156dbb" 查询result
* 指令：
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0xe5924bb08cb77290feeae43d3f6d3a96914e387400063d199d218778e2156dbb"],"id":17}' http://10.0.6.122:33050
```
* 结果
```
{"id":17,"jsonrpc":"2.0","result":{"blockHash":"0x8004de8fe8b8921a40c09e56ba4920bcaa8a32723ae99cfdcc0833e8b095ce72","blockNumber":244,"contractAddress":"0x2a2f859f2b7d9615e8d72430726310d88a7a07d4","cumulativeGasUsed":"0x37897","from":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","gasUsed":"0x37897","logs":[],"logsBloom":"0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000","status":"1","to":"0x0000000000000000000000000000000000000000","transactionHash":"0xe5924bb08cb77290feeae43d3f6d3a96914e387400063d199d218778e2156dbb","transactionIndex":0}}
```
#### 执行合约
* 将得到的合约地址"contractAddress":"0x2a2f859f2b7d9615e8d72430726310d88a7a07d4",用于设置执行合约ex_data.json的to字段
* 发送执行合约指令：
```
./cmdWallet -j ./exec_data.json -s 10.0.6.122:33050
```
* 结果
```
{"id":1,"jsonrpc":"2.0","result":"0x684fa1cbad0138a5176bd1501a6faa983b05bb1d71f9a03e6425421610147d3d"}
```
#### 查询执行合约函数结果(发出事件函数查询指令)
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x684fa1cbad0138a5176bd1501a6faa983b05bb1d71f9a03e6425421610147d3d"],"id":17}' http://10.0.6.122:33050
```
* 结果
```
{"id":17,"jsonrpc":"2.0","result":{"blockHash":"0xfc5d9faf7fd12f42f1c575d8cdcba0281bb025ed22633124ece23a3f004e1e8b","blockNumber":22,"contractAddress":"0x954bdfb68c68fa9f0590089f59184868e61f3254","cumulativeGasUsed":"0x6d2b","from":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","gasUsed":"0x6d2b","logs":[{"address":"0x2a2f859f2b7d9615e8d72430726310d88a7a07d4","blockHash":"0xfc5d9faf7fd12f42f1c575d8cdcba0281bb025ed22633124ece23a3f004e1e8b","blockNumber":22,"data":"0x000000000000000000000000000000000000000000000000000000000000000b","logIndex":0,"polarity":false,"topics":["0x8fdf6ae92aea1ef806935daa8763c1fdeeb79e0e82fb9c903dde9b215c99180f"],"transactionHash":"0x684fa1cbad0138a5176bd1501a6faa983b05bb1d71f9a03e6425421610147d3d","transactionIndex":0,"type":"mined"}],"logsBloom":"0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000004000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000020000000000000000100000000000000000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000080000000000000000000000000000000000","status":"1","to":"0x2a2f859f2b7d9615e8d72430726310d88a7a07d4","transactionHash":"0x684fa1cbad0138a5176bd1501a6faa983b05bb1d71f9a03e6425421610147d3d","transactionIndex":0}}
```
#### 查询执行合约函数结果(普通函数查询指令)
`请参照`[brc_call](https://github.com/BaerChain/cpp-lsac/wiki/BearChain:-brc_call接口使用文档)
