## BaerChain Contract deployment process

* [Edit contract](http://remix.ethereum.org)，Will automatically generate a bin file, copy the data in "object" and save；
* Generate serialized wallet Json executable file,Example：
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
