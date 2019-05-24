# BaerChain Compile Guide

### Environmental requirements
*   BaerChain requires C++14 support, requires g++5.0 or higher
*   BaerChain requires CMake support and requires cmake3.10 and above
*   BaerChain requires environment version OS ubuntu18.04, linux version 3.10 or higher

### Dependence
*   Rocksdb 5.8 and above

`    apt-get install librocksdb-dev `
    
*   Boost 1.65.1 

`    apt-get install libboost-all-dev `
 
*   Jsoncpp 1.7.4

`    apt-get install	libjsoncpp-dev `

*   depends others

`    apt-get install libjsonrpccpp-dev libjsonrpccpp-tools libcurl4-openssl-dev doxygen libargtable2-dev libhiredis-dev catch libssl-dev `

*   Jsonrpccpp 1.1 and above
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

*   Microhttpd

`    apt-get install libmicrohttpd-dev `

*   Openssl 1.0.2

`    apt-get install libcurl4-openssl-dev `

*   LevelDB

`    apt-get install libleveldb-dev `

*   Libscrypt

`    apt-get install libscrypt-dev `

*   Snappy

`    apt-get install libsnappy-dev `

*   GMP

`    apt-get install libgmp-dev `

*   When installing the dependent library, you need to install the library that the dependent library depends on, and install it according to the prompt of apt-get install.

### Compile command
*   cd cpp-lsac
*   mkdir build
*   cd build
*   cmake ..
*   make brcd

