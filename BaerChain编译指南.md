# BaerChain编译流程

### 环境要求
* BaerChain需要C++14支持，需要g++5.0以上版本。
*   BaerChain需要CMake支持，需要cmake3.10及以上版本。
*   运行环境版本 ubuntu18.04，linux版本3.10以上。

### 依赖库
*   Rocksdb 5.8及以上
    apt-get install librocksdb-dev
    
*   Boost 1.65.1 
    apt-get install libboost-all-dev
 
*   Jsoncpp 1.7.4
apt-get install	libjsoncpp-dev

*   其它依赖
    apt install libjsonrpccpp-dev libjsonrpccpp-tools libcurl4-openssl-dev doxygen libargtable2-dev libhiredis-dev catch libssl-dev

*   Jsonrpccpp 1.1及以上

 1. git clone git://github.com/cinemast/libjson-rpc-cpp.git
 2. cd libjson-rpc-cpp
 2. git checkout v1.1.1
 3. mkdir build
 4. cd build
 5. cmake .. && make
 6. sudo make install
 7. sudo ldconfig

*   Microhttpd

    apt-get install libmicrohttpd-dev

*   Openssl 1.0.2

    apt-get install libcurl4-openssl-dev

*   LevelDB

    apt-get install libleveldb-dev

*   Libscrypt

    apt-get install libscrypt-dev

*   Snappy

    apt-get install libsnappy-dev

*   GMP

    apt-get install libgmp-dev

*   安装依赖库时需要安装依赖库所依赖的库，根据apt-get install 的提示安装。

### 编译命令
*   cd cpp-lsac
*   mkdir build
*   cd build
*   cmake ..
*   make brcd

