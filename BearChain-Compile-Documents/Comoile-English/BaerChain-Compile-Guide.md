<h6 id='mulu'> </h6>


## BaerChain compilation process

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain--baer%E9%93%BE%E7%9A%84%E7%BC%96%E8%AF%91%E5%90%AF%E5%8A%A8%E9%93%BE%E6%8E%A5%E7%9B%B8%E5%85%B3%E8%AF%A6%E7%BB%86%E6%8C%87%E5%8D%97)


### [Dir]()
   * [1. Environmental requirements](#mulu1)
   * [2. Dependency library required to install cpp-lsac](#mulu2)
   * [3. Jsonrpccpp download and install](#mulu3)
   * [4. Rocksdb download and install](#mulu4)
   * [5. Source code compilation](#mulu5)

      * BaerChain only provides source code compilation for the time being, and gets the executable file "brcd" we need

<h6 id='mulu1'> </h6>

#### 1. Environmental requirements
* 	BaerChain requires "C++14" support and requires "g++5.0" or higher.
*   BaerChain requires CMake support and requires cmake3.10 or above.
*   Operating environment version ubuntu18.04, linux version 3.10 or above.

<h6 id='mulu2'> </h6>

#### 2. Dependency library required to install cpp-lsac [Back Dir](#mulu)
```
apt-get install -y cmake git libboost1.65-all-dev libssl-dev libsnappy-dev libleveldb-dev libgmp-dev libscrypt-dev libjsoncpp-dev libargtable2-dev libcurl4-openssl-dev libhiredis-dev doxygen libmicrohttpd-dev libgflags-dev
```

<h6 id='mulu3'> </h6>

#### 3. Jsonrpccpp download and install
* Note: Jsonrpccpp requires version 1.1 or higher, and can be compiled according to the first-line process
```
git clone https://github.com/cinemast/libjson-rpc-cpp
cd libjson-rpc-cpp
git checkout v1.1.1
mkdir build
cd build
cmake .. && make
sudo make install
sudo ldconfig
```

<h6 id='mulu4'> </h6>

#### 4. Rocksdb download and install [Back Dir](#mulu)
* Rocksdb compilation process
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

#### 5. Source code compilation
* After the above work is ready, you can download the source code for editing. The compilation process of the brcd execution file is as follows
```
git clone https://github.com/BaerChain/cpp-lsac.git
cd cpp-lsac
mkdir build
cd build
cmake ..
make
```
   * Remarks: The compiled executable program is in the "cpp-lsac/build/brcd" directory
