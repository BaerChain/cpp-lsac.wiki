## BaerChain数据快照使用指南

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain--baer%E9%93%BE%E7%9A%84%E7%BC%96%E8%AF%91%E5%90%AF%E5%8A%A8%E9%93%BE%E6%8E%A5%E7%9B%B8%E5%85%B3%E8%AF%A6%E7%BB%86%E6%8C%87%E5%8D%97)

## BaerChain数据快照使用指南

### 下载地址

#### tag包下载
* 下载地址：https://snapshot.baersingapore.io/download/
* 选中需要下载的版本（例：brcd-rocksdb-five-202008210841.tar.gz 为rocksdb5版本的包；brcd-rocksdb-six-202011250000.tar.gz 为rocksdb6版本的包）

#### 命令行断点下载
* wget --user='brcd_backup' --password='F3083E06@2533$48F0' -S -c https://snapshot.baersingapore.io/download/brcd-rocksdb-five-202008210841.tar.gz

### 注意事项
* 下载前请务必确认当前版本
* 查看rocksdb版本 
 ```
./brcd -V

 Databases_version:
	leveldb 1.18
	rocksdb 6.1

 ```
### 主网启动文档
* https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E4%B8%BB%E7%BD%91%E7%9A%84%E6%90%AD%E5%BB%BA

### 启动命令，指定rocksdb
* ./brcd --accountJson ./config.json -d ./data --db-path ./db -v 2 --listen 36550 --http_port 8119 --db rocksdb