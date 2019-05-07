# Brcd网络连接
#### 1、需要的配置文件：
    (1)config.json
    (2)accountJson.json
    说明：config.json主要是链的一些配置，accountJson.json配置的是自己出块账户的私钥
#### 2、一般启动命令：
    `./brcd --config config.json --accountJson accountJson.json -d ../data/data --db-path ../data/db -v 2 --listen 30040 --http_port 8081 --mining 1 --address 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec`
    说明：-d后面的路径为链信息的保存位置，--db-path为链数据的保存位置，-v为启动后的日志等级，--listen为链数据传输的端口，后面的节点连接就是使用的这个端口，--http_port为rpc接口使用的端口，发送命令给节点就是通过这个端口，--mining 为是否启动出块，1表示启动，0表示不启动，--address是自己出块账户的地址，如果当前配置的节点不需要出块，--mining和--address都可以不写
#### 3、获取自己的节点ID
    `curl -d '{"jsonrpc":"2.0","id":19,"method":"admin_nodeInfo","params":[]}' http://10.0.0.41:18081`
    说明：需要改动的就是ip地址和rpc端口，换成自己节点的。收到返回的数据里”enode”字段就是请求地址的节点id。这里需要注意下，enode字段中的ip地址是全为0的时候，需要被其他节点连接的时候，需要把全为0的ip地址改成对方可以访问的自己的ip地址。
#### 4、连接其它的节点
    `curl -d '{"jsonrpc":"2.0","id":9,"method":"admin_addPeer","params":["enode://715ac48afc2f2d30bb33608425e6e40473a2e2eb750fcdd75836367e6c2dba497268a59b91bb8e326e70187c7e4539fe6cbe715e72bebf471c9d828e6d9a200d@10.0.0.41:30031"]}' http://10.0.0.41:18122`
    说明：需要把params里改成需要连接的节点id，然后把http后面的ip地址和端口改成自己节点的ip和自己rpc的端口。