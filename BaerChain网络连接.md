# Brcd网络连接
#### 1、需要的配置文件：
* genesis.json  
* config.json  
> 说明:

> (1) genesis.json 主要是链的一些配置

> (2) config.json 配置的是自己出块账户的私钥,节点id  

#### 2、一般启动命令：
* ./brcd --config config.json --accountJson accountJson.json -d ../data/data --db-path ../data/db -v 2 --listen 30040 --http_port 8081 --mining 1 --address 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec --node-key 4tAUjwA4guRhYArjiJ9JVf7QTmNLjinc3UfChccJF6tC
* 说明
```
-d          : 后面的路径为链信息的保存位置，
--db-path   : 为链数据的保存位置，
-v          : 为启动后的日志等级，
--listen    : 为链数据传输的端口，后面的节点连接就是使用的这个端口，
--http_port : 为rpc接口使用的端口，发送命令给节点就是通过这个端口，
--mining    : 为是否启动出块，1表示启动，0表示不启动，
--address   : 是自己出块账户的地址，如果当前配置的节点不需要出块，
--node-key  : 链nodeId 私钥，如果不写则使用上次启动的nodeId，如果没有则链随机生成nodeId 
--mining    : [可以不写] 
--address   : [可以不写]
--node-key  : [可以不写] 
```
#### 3、获取自己的节点ID
* 指令
> curl -d '{"jsonrpc":"2.0","id":19,"method":"admin_nodeInfo","params":[]}' http://10.0.0.41:8081  
* 结果
```
{
    "id":19,
    "jsonrpc":"2.0",
    "result":{
        "enode":"enode://242150460fb354a98a107fc9c8c08e6376bfdf8880474df52b6676f8e36b0c52ae5a8f1e15e4985cccd14880ba119fccc9ceda37ad58699e980e2ae968305dfd@0.0.0.0:0",
        "id":"242150460fb354a98a107fc9c8c08e6376bfdf8880474df52b6676f8e36b0c52ae5a8f1e15e4985cccd14880ba119fccc9ceda37ad58699e980e2ae968305dfd",
        "ip":"0.0.0.0",
        "listenAddr":"0.0.0.0:0",
        "name":"brcd/0.9.0/Linux/GNU7.3.0/Debug",
        "ports":{
            "discovery":0,
            "listener":0
        },
        "protocols":{
            "brc":{}
        }
    }
}
```
* 说明
> (1) 需要改动的就是ip地址和rpc端口，换成自己节点的。

> (2) 收到返回的数据里”enode”字段就是请求地址的节点id。

> (3) 注意：enode字段中的ip地址全为0时，需要被其他节点连接时，要把全为0的ip地址，改成对方可以访问的ip地址。

#### 4、连接其它的节点

> curl -d '{"jsonrpc":"2.0","id":9,"method":"admin_addPeer","params":["enode://242150460fb354a98a107fc9c8c08e6376bfdf8880474df52b6676f8e36b0c52ae5a8f1e15e4985cccd14880ba119fccc9ceda37ad58699e980e2ae968305dfd@10.0.0.41:30031"]}' http://10.0.0.41:18122

> 说明：需要把params里改成需要连接的节点id，然后把http后面的ip地址和端口，改成自己节点的ip和自己rpc的端口。  

genesis.json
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
    "minimumDifficulty":"0x14",
    "dposEpochInterval": 0,
    "dposVarlitorInterval":1000,
    "dposBlockInterval": 1000
  },
  "genesis": {
    "nonce": "0x0000000000000042",
    "difficulty": "0x200",
    "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "author": "0x0000000000000000000000000000000000000000",
    "timestamp": "0x00",
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "extraData": "0x11bbe8db4e347b4e8c937c1c8370e4b5ed33adb3db69cbdb7a38e1e50b1b82fa",
    "gasLimit": "0x7ffffffffffffffffffff",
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
        "genesisVarlitor": [
        ]
    },
    "00000000000000000000000000000000766f7465":{
        "currency":{
                "cookies": "0",
                "fcookie": "2900000000000000",
                "brc": "2900000000000000"
        }
    },
    "042610e447c94ff0824b7aa89fab123930edc805":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "580000000000000000000"
        }
    },
    "e523e7c59a0725afd08bc9751c89eed6f8e16dec":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "580000000000000000000"
        }
    },
    "6e8c3d142894db1e06a026497f6b506c49069908":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "580000000000000000000"
        }
    }
}
}

```
config.json
```json
{
  "private_key":[
    "3AkfCdQgj3cac7JfXfs16gTNGcUgz8HXFJxedjXdDnxM",
    "684Yp98vAVcn5wG4tSmwxrVpAkKxkv81MPeuyvWiuYdx",
    "8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve",
    "DTzq6DsXGiQMVvRsXAXr3CvCxNaQaqZQBUHgPMsXPiiD"
  ],
  "peer_host":[
    {
        "node_id":"9fb8c2fb7441cae64a2e23e2590e79c931d7b32c647fa4c13d76a3362442d5607854d17e19d900b3cb3a3f50a79ea3119846e7569131cb415b14c6b7d2c3ba1a",
        "host":"10.0.0.41:37400"
    }
  ]
}


```

#### 附:关于genesis.json字段的说明  
```
"sealEngine"           : 共识算法  
"accountStartNonce"    : 账户起始nonce值  
"networkID"            : 网络id  
"chainID"              : 链id  
"maximumExtraDataSize" : 附加数据的最大字节数 
"tieBreakingGas"       : 默认为false, 
"minGasLimit"          : 区块中交易最小消耗  
"maxGasLimit"          : 区块中交易最大消耗  
"minimumDifficulty"    : 区块最低难度
"dposEpochInterval"    ：出块周期持续事件 0:表示永久  
"dposVarlitorInterval" ：一个出块节点出块时间  
"dposBlockInterval"    ：出一个块最长时间  
"genesis"              ：表示里面为创世区块的信息  
"nonce"                ：随机数，对应创世区块 Nonce 字段  
"difficulty"           ：难度系数，对应创世区块 Difficulty 字段。搭建私有链时，需要根据情况选择合适的难度值，以便调整出块  
"mixHash"              ：一个哈希值，对应创世区块的MixDigest字段。和 nonce 值一起证明在区块上已经进行了足够的计算。  
"author"               ：一个地址，创世区块的生成者的地址  
"timestamp"            ：UTC时间戳，对应创世区块 Time字段  
"parentHash"           ：一个hash，创世区块父节点的hash  
"extraData"            ：额外数据，对应创世区块 Extra 字段  
"gasLimit"             ：燃料上限，对应创世区块 GasLimit 字段  
"sign"                 ：签名，创世区块为130位的0  
"accounts"             ：000000000067656e657369735661726c69746f72这个地址下的genesisVarlitor里存的是出块用的地址
                         0000000067656e6573697343616e646964617465这个地址下的genesisVarlitor里存的是备用出块用的地址
"currency"             : 需要配置的币种。（brc:链币， cookies：燃料币，fcookie：冻结的燃料币数量）
```
