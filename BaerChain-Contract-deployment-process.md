### Prepare before deploying the contract
#### Follow the example below to complete the deployment contract and the Json file to execute the contract:
* Parameters explain
```
from     : [40 bytes]  The contract deployer address, or the address of the caller when the contract is executed
to       : [40 bytes] The deployment contract is filled with zero or null, or the contract address  when the contract is executed
value    : ignores the value, which is 0 when the contract is deployed and executed
data     : array structure
           > type: a value of 5 indicates the deployment contract, and 6 indicates the invocation contract
           > contract: the hash value of the method signature and encoding parameters, which is the 'input' content when the contract is deployed and executed
nonce    : +1 is required after each deployment and contract execution
gas      : gas integer for transaction execution
gasPrice : the gasPrice integer used for each gas payment
keys     : the private key of the transaction signature, that is, the private key of the deployer when the contract is deployed and the private key of the caller when the contract is invoked
```
* Deployment of contract Json file de_data.json：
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
* Call the contract Json file ex_data.json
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
* Place the 'de_data.json' and 'ex_data.json' files in the same directory as the executable cmdWallet file
### Deploy the contract and execute the contract method
### Deployment of contract
* [Edit contract](http://remix.ethereum.org), edit the contract in the online editor
* Deploy the compiled contract, copy the input and replace the contract in the 'de_data.json' file above
* Compile the wallet command
```
cd cpp-lsac/build
make cmdWallwt
```
#### Perform the wallet
* cd build/wallet/cmdWallet ('de_data.json' above and 'ex_data.json' below need to be in this directory)
* Sample input instructions (address and port as actually entered)
```
./cmdWallet -j ./de_data.json -s 10.0.6.122:33050
```
* result
```
{"id":1,"jsonrpc":"2.0","result":"0xe5924bb08cb77290feeae43d3f6d3a96914e387400063d199d218778e2156dbb"}
```
#### Query the deployment contract result
* Query the result for the transaction hash obtained above
* command
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0xe5924bb08cb77290feeae43d3f6d3a96914e387400063d199d218778e2156dbb"],"id":17}' http://10.0.6.122:33050
```
* result
```
{"id":17,"jsonrpc":"2.0","result":{"blockHash":"0x8004de8fe8b8921a40c09e56ba4920bcaa8a32723ae99cfdcc0833e8b095ce72","blockNumber":244,"contractAddress":"0x2a2f859f2b7d9615e8d72430726310d88a7a07d4","cumulativeGasUsed":"0x37897","from":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","gasUsed":"0x37897","logs":[],"logsBloom":"0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000","status":"1","to":"0x0000000000000000000000000000000000000000","transactionHash":"0xe5924bb08cb77290feeae43d3f6d3a96914e387400063d199d218778e2156dbb","transactionIndex":0}}
```
#### To perform the contract
* To get the contract address "contractAddress" : "0 x2a2f859f2b7d9615e8d72430726310d88a7a07d4", used to set the contract execution ex_data. Json to field
* command
```
./cmdWallet -j ./exec_data.json -s 10.0.6.122:33050
```
* reslult
```
"id":1,"jsonrpc":"2.0","result":"0x684fa1cbad0138a5176bd1501a6faa983b05bb1d71f9a03e6425421610147d3d"}
```
#### Query execution contract function result (emit event function query command)
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x684fa1cbad0138a5176bd1501a6faa983b05bb1d71f9a03e6425421610147d3d"],"id":17}' http://10.0.6.122:33050
```
* result
```
{"id":17,"jsonrpc":"2.0","result":{"blockHash":"0xfc5d9faf7fd12f42f1c575d8cdcba0281bb025ed22633124ece23a3f004e1e8b","blockNumber":22,"contractAddress":"0x954bdfb68c68fa9f0590089f59184868e61f3254","cumulativeGasUsed":"0x6d2b","from":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","gasUsed":"0x6d2b","logs":[{"address":"0x2a2f859f2b7d9615e8d72430726310d88a7a07d4","blockHash":"0xfc5d9faf7fd12f42f1c575d8cdcba0281bb025ed22633124ece23a3f004e1e8b","blockNumber":22,"data":"0x000000000000000000000000000000000000000000000000000000000000000b","logIndex":0,"polarity":false,"topics":["0x8fdf6ae92aea1ef806935daa8763c1fdeeb79e0e82fb9c903dde9b215c99180f"],"transactionHash":"0x684fa1cbad0138a5176bd1501a6faa983b05bb1d71f9a03e6425421610147d3d","transactionIndex":0,"type":"mined"}],"logsBloom":"0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000004000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000020000000000000000100000000000000000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000080000000000000000000000000000000000","status":"1","to":"0x2a2f859f2b7d9615e8d72430726310d88a7a07d4","transactionHash":"0x684fa1cbad0138a5176bd1501a6faa983b05bb1d71f9a03e6425421610147d3d","transactionIndex":0}}
```
* Query execution contract function result (normal function query command)
```
`please refer to : `[brc_call]https://github.com/BaerChain/cpp-lsac/wiki/BearChain:-brc_call-interface-parsing





```
Deploy contract Json file 'deploy_data.json'：
{
  "source": [
    {
      "from": "e523e7c59a0725afd0812345679eed6f8e16ded",
      "to": "0x0000000000000000000000000000000000000000",//Must be empty or 0
      "value": "0",//ignore
      "data": [
        {
          "type": 5, //5 Indicates a deployment contract
          "contract": "Compile the contract to generate the "object" data of the bin file"
        }
      ],
      "nonce": "0x00",
      "gas": "0x138800",
      "gasPrice": "0x1388"
    }
  ],
  "keys": [
    "8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4qsdxcfgZba"//Transaction signature private key
  ]
}
```

* Assemble the signature Json and send the transaction through the wallet：
```
 Send a signed transaction order, example：
./cmdWallet -j ./ex_data.json -s 106.15.224.246:8081
```

### Steps：
#### Deployment contract
* compile command：
```
cd cpp-lsac/build
make cmdWallwt
```
* Start the chain
```
cd build/wallet/cmdWallet
The above deploy_data.json and the following exec_data.json need to be placed in this directory 
```
* instruction：
`./cmdWallet -j ./deploy_data.json -s 106.15.224.246:8081`

* result：
`{"id":1,"jsonrpc":"2.0","result":"0xd064aa688213a2a394e8141bb7bc498e1f88c5013de020d12c635e3d35d7875c"}`

#### Use the transaction hash obtained above:"0xd064aa688213a2a394e8141bb7bc498e1f88c5013de020d12c635e3d35d7875c" Inquire result
* instruction：
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0xd064aa688213a2a394e8141bb7bc498e1f88c5013de020d12c635e3d35d7875c"],"id":17}' http://106.15.224.246:8091
```
* result：
```
{"id":17,"jsonrpc":"2.0","result":{"blockHash":"0xe35ec1bbc4adb1f3f6d1e6dab4b7f9fb5bac815c9ebecea7e3eb90affd86fbb5","blockNumber":461,"contractAddress":"**0x1b8004ef9a5dfb83b46b70b83eac577626f1d402**","cumulativeGasUsed":"0x2d3e7","from":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","gasUsed":"0x2d3e7","logs":[],"logsBloom":"000","status":"1","to":"0x0000000000000000000000000000000000000000","transactionHash":"0xd064aa688213a2a394e8141bb7bc498e1f88c5013de020d12c635e3d35d7875c","transactionIndex":0}}
```
#### The contract address that will be obtained "0x1b8004ef9a5dfb83b46b70b83eac577626f1d402",To field for setting the execution contract.

```
Call contract Json file 'exec_data.json'：
{
  "source": [
    {
      "from": "e523e7c59a0725afd0812345679eed6f8e16ded",
      "to": "0x1b8004ef9a5dfb83b46b70b83eac577626f1d402",
      "value": "0",
      "data": [
        {
          "type": 6, // 6 Indicates the calling contract
          "contract":"0x6ee77baa" // Execute the bytes data of the contract parameters
        }
      ],
      "nonce": "0x1",
      "gas": "0x138800",
      "gasPrice": "0x13880"
    }
  ],
  "keys": [
    "8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4qsdxcfgZba" //Transaction signature private key
  ]
}
```
#### Send execution contract instruction：
`./cmdWallet -j ./exec_data.json -s 106.15.224.246:8081`
