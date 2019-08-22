## BearChain 主网的连接

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain--baer%E9%93%BE%E7%9A%84%E7%BC%96%E8%AF%91%E5%90%AF%E5%8A%A8%E9%93%BE%E6%8E%A5%E7%9B%B8%E5%85%B3%E8%AF%A6%E7%BB%86%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### [目录]()
#### [1. 文件准备](#mulu1)
* [1.1 config.json文件说明](#mulu4)
   * [参数说明](#mulu5)
* [1.2 brcd执行文件说明](#mulu6)
#### [2. 启动指令](#mulu7)


<h6 id='mulu1'> </h6>

### 1. 文件准备
* 主网的连接需要config.json 和 执行文件brcd,如下说明
  

<h6 id='mulu4'> </h6>

#### 1.1 config.json文件   [返回目录](#mulu)
   * 主要为要连接的主网节点的NodeId和IP端口,以下为主网连接的3个节点  
```json
{
  "private_key":[
  ],
  "peer_host":[
        {
            "node_id":"0a829bd8bc46e26762c9af2907f3be232af90e324a8a9d0e7a19c2136e55c66cbf6a6ac36cb0114f307c072cdb0fdbd689b96cef108bac889b4e0689b0e101dc",
            "host":"47.56.22.178:30333"
        },
        {
            "node_id":"fec6c957215ca1f59178941f0de2aaf97db22b9e6ebc702723fa649cbc48b512421ffa9b704a7ee7940017a0e26f192ddd95c49abe203d5504a3ef58fda2f9ab",
            "host":"8.208.76.101:30333"
        },
        {
            "node_id":"8ecf79f7331bd3cf490c7779172b1414401cb9dc18bf9a50c07d2c12fe3927983761fdbc2a9301067ecd148ec1a27ef2884eacb0e371dcc71657d39deb898b23",
            "host":"161.117.85.168:30333"
        }
  ]
}

```


<h6 id='mulu5'> </h6>

* config.json文件的参数说明   [返回目录](#mulu)
```
private_key : 默认为空
peer_host   : 连接的节点
			> node_id : 连接的节点NodeId
			> host    : 服务器的ip和端口
```

<h6 id='mulu6'> </h6>

#### 1.2 brcd执行文件说明    [返回目录](#mulu)
* 请查看[BaerChain-编译指南](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E7%BC%96%E8%AF%91%E6%8C%87%E5%8D%97)得到我们需要的brcd执行文件


* 现在执行文件brcd和文件config.json都准备完成(建议放在同一目录下),以下开始连接主网

<h6 id='mulu7'> </h6>

#### 2. 启动指令   [返回目录](#mulu)
* ./brcd --accountJson ./config.json -d ./data --db-path ./db -v 2 --listen 36550 --http_port 8119

* 参数说明
```
--accountJson : 此字段表示读取配置文件, ./config.json 为配置文件的路径和配置文件
-d            : 后面的路径为链信息的保存位置
--db-path     : 为链数据的保存位置
-v            : 为启动后的日志等级
--listen      : 为链数据传输的端口，如果搭建多节点连接的就是这个端口
--http_port   : 为rpc接口使用的端口，发送命令给节点就是通过这个端口
``` 


