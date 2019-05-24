## BaerChain address and nodeID generation process

### nodeID generation process
* Compile brcd
* Configuring config.json creation files
* execute program

> ./brcd --config /Users/friday/Documents/txt/master/config.json -d ./data/data --db-path ./data/db

* Wait for the program to execute, there will be a log output, as follows:

> Node ID: enode://fa9ac6d54f551fe390b457cf123f97fcaa179d78265f035af8e73dcdbd6f1860f78b52b87281411e4cdaba140591a5b11956faf7d2cf7341528069374f8a4e41@0.0.0.0:0 listenPort:30041

* among them 
> fa9ac6d54f551fe390b457cf123f97fcaa179d78265f035af8e73dcdbd6f1860f78b52b87281411e4cdaba140591a5b11956faf7d2cf7341528069374f8a4e41为NodeID

### Generate address flow
* Execute in the build directory
> make cmdWallet

* run

> ./wallet/cmdWallet/cmdWallet -g 1

* The program will randomly generate the private key and address
```
private key : BsnPYZVDL4tmvSCw2scjVxrp13kyYNsry6SPuoLYinbX
address     : 9e360667fa687df6e18ba458e8b1ea27e9e292c8
```

* The above process generates address and private key methods for reference only, and can be generated separately. Please ensure that the private key is not leaked.

* [Generate a private key method separately](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography)