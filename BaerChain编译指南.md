# BaerChain编译流程

### 环境要求
* 	BaerChain需要C++14支持，需要g++5.0以上版本。
*   BaerChain需要CMake支持，需要cmake3.10及以上版本。
*   运行环境版本 ubuntu18.04，linux版本3.10以上。

### 编译命令
*	git clone https://github.com/BaerChain/cpp-lsac.git
*   cd cpp-lsac
*   mkdir build
*   cd build
*   cmake ..
*   make brcd

### cpp-lsac所需依赖库
#####   Boost 1.65.1 

    apt-get install libboost1.65-all-dev

#####	openssl

	apt-get install libssl-dev
	
#####	snappy

	apt-get install libsnappy-dev
#####   LevelDB

    apt-get install libleveldb-dev

#####	gmp
	
	apt-get install gmp
	
#####	scrypt
	
	apt-get install libscrypt-dev
	

#####   Jsonrpccpp 1.1及以上

*	编译流程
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
*	所需依赖库
```
apt-get install libjsoncpp-dev
apt-get install libargtable2-dev
apt-get install libcurl4-openssl-dev
apt-get install libhiredis-dev
apt-get install doxygen
apt-get install libmicrohttp-dev
```

#####   Rocksdb
*	编译流程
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
*	rocksdb所需依赖
```
apt-get install libgflags-dev
```
