## BaerChain地址+nodeID生成流程

### nodeID生成流程
* 编译brcd
* 配置config.json创世文件
* 执行程序

`./brcd --config /Users/friday/Documents/txt/master/config.json -d ./data/data --db-path ./data/db`

* 等待程序执行，会有日志输出，具体如下：
```
Node ID: enode://fa9ac6d54f551fe390b457cf123f97fcaa179d78265f035af8e73dcdbd6f1860f78b52b87281411e4cdaba140591a5b11956faf7d2cf7341528069374f8a4e41@0.0.0.0:0 listenPort:30041

其中fa9ac6d54f551fe390b457cf123f97fcaa179d78265f035af8e73dcdbd6f1860f78b52b87281411e4cdaba140591a5b11956faf7d2cf7341528069374f8a4e41为NodeID
```

### 生成地址流程
* 编译目录下执行

`make cmdWallet`

* 运行

` cmdWallet -j 1`

* 程序会随机生成私钥和地址
```
private key: BsnPYZVDL4tmvSCw2scjVxrp13kyYNsry6SPuoLYinbX
address : 9e360667fa687df6e18ba458e8b1ea27e9e292c8
```

* 以上流程生成地址与私钥方法仅供参考，可以自己另行生成，请务必保证私钥不外泄

* [另行生成私钥方法1](https://baike.baidu.com/item/%E6%A4%AD%E5%9C%86%E5%8A%A0%E5%AF%86%E7%AE%97%E6%B3%95/10305582?fr=aladdin)

* [另行生成私钥方法2](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography)