## BaerChain编译流程

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain--baer%E9%93%BE%E7%9A%84%E7%BC%96%E8%AF%91%E5%90%AF%E5%8A%A8%E9%93%BE%E6%8E%A5%E7%9B%B8%E5%85%B3%E8%AF%A6%E7%BB%86%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### [目录]()
   * [1. 环境要求](#mulu1)
   * [2. 安装cpp-lsac所需依赖库](#mulu2)
   * [3. Jsonrpccpp 下载及安装](#mulu3)
   * [4. Rocksdb 下载及安装](#mulu4)
   * [5. 源码编译](#mulu5)

      * BaerChain暂时只提供源码编译,得到我们需要的执行文件brcd

<h6 id='mulu1'> </h6>

#### 1. 环境要求  
* 	BaerChain需要C++14支持，需要g++5.0以上版本。
*   BaerChain需要CMake支持，需要cmake3.10及以上版本。
*   运行环境版本 ubuntu18.04，linux版本3.10以上。

<h6 id='mulu2'> </h6>

#### 2. 安装cpp-lsac所需依赖库 [返回目录](#mulu)
```
apt-get install -y cmake git libboost1.65-all-dev libssl-dev libsnappy-dev libleveldb-dev libgmp-dev libscrypt-dev libjsoncpp-dev libargtable2-dev libcurl4-openssl-dev libhiredis-dev doxygen libmicrohttpd-dev libgflags-dev
```

<h6 id='mulu3'> </h6>

#### 3. Jsonrpccpp 下载及安装
* 说明: Jsonrpccpp需要1.1或者更高版本,可按照一线流程进行编译
```
git clone git://github.com/cinemast/libjson-rpc-cpp.git
cd libjson-rpc-cpp
git checkout v1.1.1
mkdir build
cd build
cmake .. && make
sudo make install
sudo ldconfig
```

<h6 id='mulu4'> </h6>

#### 4. Rocksdb 下载及安装 [返回目录](#mulu)
* Rocksdb编译流程
```
git clone https://github.com/facebook/rocksdb.git
cd rocksdb
git checkout 6.1.fb
mkdir build
cd build 
cmake ..
make
cp librocksdb.* /usr/local/lib/
cd ..
cp -r include/rocksdb /usr/local/include/

```
<h6 id='mulu5'> </h6>

#### 5. 源码编译
* 上述工作准备好后,就可以下载源码进行编辑, brcd执行文件的编译流程如下
```
git clone https://github.com/BaerChain/cpp-lsac.git
cd cpp-lsac
mkdir build
cd build
cmake ..
make brcd
```
   * 备注: 编译好的可执行程序在cpp-lsac/build/brcd目录下
   
   
   
   
   
   
   
