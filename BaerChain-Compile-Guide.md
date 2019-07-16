# BaerChain Compile Guide

### Environmental requirements
*   BaerChain requires C++14 support, requires g++5.0 or higher
*   BaerChain requires CMake support and requires cmake3.10 and above
*   BaerChain requires environment version OS ubuntu18.04, linux version 3.10 or higher

### Compile command
*	git clone https://github.com/BaerChain/cpp-lsac.git
*   cd cpp-lsac
*   mkdir build
*   cd build
*   cmake ..
*   make brcd


### Dependence
#####   Boost 1.65.1 

    apt-get install libboost1.65-all-dev

#####	openssl

	apt-get install libssl-dev
	
#####	snappy

	apt-get install libsnappy-dev
#####   LevelDB

    apt-get install libleveldb-dev

#####	gmp
	
	apt-get install libgmp-dev
	
#####	scrypt
	
	apt-get install libscrypt-dev
	

#####   Jsonrpccpp 1.1

*	Compile command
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
*	Dependence
```
apt-get install libjsoncpp-dev
apt-get install libargtable2-dev
apt-get install libcurl4-openssl-dev
apt-get install libhiredis-dev
apt-get install doxygen
apt-get install libmicrohttpd-dev
```

#####   Rocksdb
*	Compile command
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
*	Dependence
```
apt-get install libgflags-dev
```


