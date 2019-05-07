# Brcd网络连接
#### 1、需要的配置文件：
(1)config.json  
(2)accountJson.json  
说明：config.json主要是链的一些配置，accountJson.json配置的是自己出块账户的私钥  
#### 2、一般启动命令：
`./brcd --config config.json --accountJson accountJson.json -d ../data/data --db-path ../data/db -v 2 --listen 30040 --http_port 8081 --mining 1 --address 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec`  
*说明：-d后面的路径为链信息的保存位置，--db-path为链数据的保存位置，-v为启动后的日志等级，--listen为链数据传输的端口，后面的节点连接就是使用的这个端口，--http_port为rpc接口使用的端口，发送命令给节点就是通过这个端口，--mining 为是否启动出块，1表示启动，0表示不启动，--address是自己出块账户的地址，如果当前配置的节点不需要出块，--mining和--address都可以不写  
#### 3、获取自己的节点ID
`curl -d '{"jsonrpc":"2.0","id":19,"method":"admin_nodeInfo","params":[]}' http://10.0.0.41:18081`  
说明：需要改动的就是ip地址和rpc端口，换成自己节点的。收到返回的数据里”enode”字段就是请求地址的节点id。这里需要注意下，enode字段中的ip地址是全为0的时候，需要被其他节点连接的时候，需要把全为0的ip地址改成对方可以访问的自己的ip地址。  
#### 4、连接其它的节点
`curl -d '{"jsonrpc":"2.0","id":9,"method":"admin_addPeer","params":["enode://715ac48afc2f2d30bb33608425e6e40473a2e2eb750fcdd75836367e6c2dba497268a59b91bb8e326e70187c7e4539fe6cbe715e72bebf471c9d828e6d9a200d@10.0.0.41:30031"]}' http://10.0.0.41:18122`  
说明：需要把params里改成需要连接的节点id，然后把http后面的ip地址和端口改成自己节点的ip和自己rpc的端口。  

config.json
```json
{
  "sealEngine":"SHDpos",
  "params": {
    "accountStartNonce": "0x00",
    "networkID": "0x0",
    "chainID": "0x0",
    "maximumExtraDataSize": "0x20",
    "tieBreakingGas": false,
    "minGasLimit": "0x1388",
    "maxGasLimit": "7fffffffffffffffffffff",
    "gasLimitBoundDivisor": "0x0400",
    "minimumDifficulty": "0x0200",
    "difficultyBoundDivisor": "0x080",
    "durationLimit": "0x0d",
    "blockReward": "0x4563918244F40000",
    "dposEpochInterval": 0,
    "dposVarlitorInterval":1000,
    "dposBlockInterval": 1000,
    "dposMaxvarlitorNum": 21
  },
  "genesis": {
    "nonce": "0x0000000000000042",
    "difficulty": "0x200",
    "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "author": "0x0000000000000000000000000000000000000000",
    "timestamp": "0x00",
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "extraData": "0x11bbe8db4e347b4e8c937c1c8370e4b5ed33adb3db69cbdb7a38e1e50b1b82fa",
    "gasLimit": "0x0xffffffffffffffffffffffffffffff",
    "sign":"0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  },
  "accounts":{
    "000000000067656e657369735661726c69746f72":{
        "genesisVarlitor": [
            "042610e447c94ff0824b7aa89fab123930edc805",
            "e523e7c59a0725afd08bc9751c89eed6f8e16dec"
            ]
    },
    "0000000067656e6573697343616e646964617465":{
        "genesisVarlitor": []
    }
}
}

```
accountJson.json
```json
{
  "account":["3AkfCdQgj3cac7JfXfs16gTNGcUgz8HXFJxedjXdDnxM",
	  "8EX26raBp7L4YbDpWKbkGMgWewwcDyVFr8UGHdjCzJoL"]
}

```