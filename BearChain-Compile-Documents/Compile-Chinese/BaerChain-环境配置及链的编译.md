### BaerChain编译流程

* BaerChain暂时只提供源码编译,得到我们需要的执行文件brcd

#### 环境要求
* 	BaerChain需要C++14支持，需要g++5.0以上版本。
*   BaerChain需要CMake支持，需要cmake3.10及以上版本。
*   运行环境版本 ubuntu18.04，linux版本3.10以上。

#### 安装cpp-lsac所需依赖库
```
apt-get install -y cmake git libboost1.65-all-dev libssl-dev libsnappy-dev libleveldb-dev libgmp-dev libscrypt-dev libjsoncpp-dev libargtable2-dev libcurl4-openssl-dev libhiredis-dev doxygen libmicrohttpd-dev libgflags-dev
```

#### Jsonrpccpp 下载及安装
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


#### Rocksdb 下载及安转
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

#### 上述工作准备好后,就可以下载源码进行编辑了
* brcd执行文件的编译流程
```
git clone https://github.com/BaerChain/cpp-lsac.git
cd cpp-lsac
mkdir build
cd build
cmake ..
make brcd
```
   * 备注: 编译好的可执行程序在cpp-lsac/build/brcd目录下
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   