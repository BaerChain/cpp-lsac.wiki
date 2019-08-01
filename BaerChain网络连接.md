# Brcd网络连接
#### 1、需要的配置文件：
* genesis.json  
* config.json  
> 说明:

> (1) genesis.json 主要是链的一些配置

> (2) config.json 配置的是自己出块账户的私钥,节点id  

#### 2、一般启动命令：
* ./brcd --config ./gensis.json --accountJson ./config.json -d ./data --db-path ./db -v 2 --log-channels  warn error --listen 36575 --http_port 8119 -n 10.0.5.40:8119/pushData  -a d15c70cb560cea42995c9f52858778aa8b08c1c1 -m on
* 说明
```
-d          : 后面的路径为链信息的保存位置，
--db-path   : 为链数据的保存位置，
-v          : 为启动后的日志等级，
--listen    : 为链数据传输的端口，后面的节点连接就是使用的这个端口，
--http_port : 为rpc接口使用的端口，发送命令给节点就是通过这个端口，
-n			: 服务器ip和端口,
-a   		: 是自己出块账户的地址，如果当前配置的节点不需要出块，
-m		    : 为是否启动出块.
``` 
#### 3、genesis.json 和 config.json
* genesis.json
```json
{
  "sealEngine":"SHDpos",
  "params": {
    "accountStartNonce": "0x00",
    "networkID": "0x0",
    "chainID": "0x1",
    "maximumExtraDataSize": "0x20",
    "tieBreakingGas": false,
    "minGasLimit": "0x1388",
    "maxGasLimit": "7fffffffffffffffffffff",
    "minimumDifficulty":"0x14",
    "dposEpochInterval": 0,
    "dposVarlitorInterval":1000,
    "dposBlockInterval": 1000
  },
  "genesis":{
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
            "e79fead329b69540142fabd881099c04424cc49f",
            "db1874c67cf3628690c795f0553e0e2904b02ffd",
            "c3eb4d16a99e0a04de3242729a759a45809d2628",
            "02b3d7c2f9f53f5bbcb3794da5282566f5632b46",
            "d15c70cb560cea42995c9f52858778aa8b08c1c1",
            "880bb80005873e49e7a6bb126d3c74315688fd36"
            ]
    },
    "0000000067656e6573697343616e646964617465":{
        "genesisVarlitor": []
    },
    "0x000000000000000000000042616572436861696e":{
        "currency":{
                "cookies": "0",
                "fcookie": "2900000000000000",
                "brc": "2900000000000000"
        }
    },
    "e79fead329b69540142fabd881099c04424cc49f":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "2900000000000000"
        }
    },
    "db1874c67cf3628690c795f0553e0e2904b02ffd":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "29000000000000000000"
        }
    },
    "c3eb4d16a99e0a04de3242729a759a45809d2628":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "29000000000000000000"
        }
    }
}
}



```
* config.json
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
    },
    {
        "node_id":"d2880492d135f19bf3d92fb5dd081b13e62646783ed460e7cc327e44fe036dcf04cd6e8132e9e6d90c3110356a403a281ae6c2368f976244d7f3b30ae857ed6a",
        "host":"10.0.5.228:30001"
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

