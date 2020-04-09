<h6 id='mulu'> </h6>


## BearChain mainnet connection

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain--baer%E9%93%BE%E7%9A%84%E7%BC%96%E8%AF%91%E5%90%AF%E5%8A%A8%E9%93%BE%E6%8E%A5%E7%9B%B8%E5%85%B3%E8%AF%A6%E7%BB%86%E6%8C%87%E5%8D%97)



### [Dir]()
#### [1. File preparation](#mulu1)
* [1.1 config.json file description](#mulu4)
   * [Parameter Description](#mulu5)
* [1.2 brcd execution file description](#mulu6)
#### [2. Start command](#mulu7)


<h6 id='mulu1'> </h6>

### 1. File preparation
* The main network connection requires config.json and the execution file brcd, as explained below


<h6 id='mulu4'> </h6>

#### 1.1 config.json file   [Back Dir](#mulu)
   * Mainly the NodeId and IP port of the main network node to be connected, the following are the 3 nodes connected to the main network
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

* config.json file parameter description   [Back Dir](#mulu)
```
private_key : Default is empty
peer_host   : Connected node
			> node_id : Connected node NodeId
			> host    : Server ip and port
```

<h6 id='mulu6'> </h6>

#### 1.2 brcd execution file description    [Back Dir](#mulu)
* please check [BaerChain Compilation Guide](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-Compile-Guide), get the brcd execution file we need


* Now the execution file brcd and file config.json are ready to be completed (recommended to be placed in the same directory), the following starts to connect to the main network

<h6 id='mulu7'> </h6>

#### 2. Start command   [Back Dir](#mulu)
* ./brcd --accountJson ./config.json -d ./data --db-path ./db -v 2 --listen 36550 --http_port 8119

* Parameter Description
```
--accountJson : This field means to read the configuration file, "./config.json" is the path and configuration file of the configuration file
-d            : The path behind is where the chain information is saved
--db-path     : Where to save the chain data
-v            : Is the log level after startup
--listen      : It is a port for chain data transmission. If you build a multi-node connection, this port
--http_port   : The port used for the rpc interface, the command is sent to the node through this port
```


