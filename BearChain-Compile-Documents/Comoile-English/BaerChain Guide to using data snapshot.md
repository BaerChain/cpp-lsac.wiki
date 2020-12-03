## BaerChain Guide to using data snapshot

##### [Back to home page directory](https://github.com/BaerChain/cpp-lsac/wiki/table-of-Contents)
##### [Return to parent directory](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-Compilation-Related-Guide)

### Download address

#### Tag package download
* Download address:https://snapshot.baersingapore.io/download/
* Select the version you want to download (example:brcd-rocksdb-five-202008210841.tar.gz Package for rocksdb5 version;brcd-rocksdb-six-202011250000.tar.gz The version of the package is rocksdb6)

#### Command line breakpoint Download
* wget --user='brcd_backup' --password='F3083E06@2533$48F0' -S -c https://snapshot.baersingapore.io/download/brcd-rocksdb-five-202008210841.tar.gz

### matters needing attention
* Please confirm the current version before downloading
* View rocksdb version 
 ```
./brcd -V

 Databases_version:
	leveldb 1.18
	rocksdb 6.1

 ```
### Main network startup document
* https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E4%B8%BB%E7%BD%91%E7%9A%84%E6%90%AD%E5%BB%BA

### Start the command, specifying rocksdb
* ./brcd --accountJson ./config.json -d ./data --db-path ./db -v 2 --listen 36550 --http_port 8119 --db rocksdb