<h6 id='mulu'> </h6>

## 离线钱包的使用指南

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E9%92%B1%E5%8C%85%E7%9A%84%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

## [目录]()
### [1. 生成地址和私钥方法](#mulu1)
* [1.1 生成地址和私钥流程](#mulu1)
* [1.2 base58转换私钥格式1(暂只支持测试网)](#mulu2)
* [1.3 base58转换私钥格式2(暂只支持测试网)](#mulu3)
### [2. 离线钱包的使用](#mulu4)
### [3. 新地址原理](#mulu5)
* [3.1 BearChain新地址生成原理](#mulu5)
* [3.2 新地址生成示例](#mulu6)
* [3.3 新地址转旧地址+校验示例](#mulu7)

---


<h6 id='mulu1'> </h6>

### 1. 生成地址和私钥方法   [返回目录](#mulu)
#### 1.1 生成地址和私钥流程
* 编译目录下执行 获取cmdWallet 执行文件
```
cd cpp-lsac/build : 进入目录
cmake ..          : 执行指令
make              : 执行指令   
cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件

```
* 运行
```
 ./wallet/cmdWallet/cmdWallet -g 1
```
* 程序会随机生成私钥和地址
```
private-key: wDnHJb3kRV7YnUojQ6sjYnfbe93vK1YVCHHPV71GAcA
address    : a49c22485d140e7c725a9d40ce801d19dbb88784
public-key : cd4846e7f5ab2d29e85e033f89cb7000a49bd223ca9fd5df5ef7c162740a7cb1336006807d5e2b8d1c6760922e7399e8ffd3261a16f4c33dd81a41a31822600f
```
* 备注: 生成地址方法，会调用std::random_device 获取随机数，该方法只允许在Linux使用;在特定平台特定版本下,std::random_device 获取的随机数熵值不足,私钥有被预测的危险。

* 以上流程生成地址与私钥方法仅供参考，可以自己另行生成，请务必保证私钥不外泄

* [另行生成私钥方法](https://baike.baidu.com/item/%E6%A4%AD%E5%9C%86%E5%8A%A0%E5%AF%86%E7%AE%97%E6%B3%95/10305582?fr=aladdin)


<h6 id='mulu2'> </h6>

#### 1.2 base58转换私钥格式1 [返回目录](#mulu)
* 指令
```
./cmdWallet --pri-tf wDnHJb3kRV7YnUojQ6sjYnfbe93vK1YVCHHPV71GAcA
```
* 返回结果
```
address : a49c22485d140e7c725a9d40ce801d19dbb88784
pri-base58 : wDnHJb3kRV7YnUojQ6sjYnfbe93vK1YVCHHPV71GAcA
pri-big int : 0de3d09c2ee9e4c34e47a68edea0ebec6386e9477e6b5c389ff5bfbe8dd34a53
public address : cd4846e7f5ab2d29e85e033f89cb7000a49bd223ca9fd5df5ef7c162740a7cb1336006807d5e2b8d1c6760922e7399e8ffd3261a16f4c33dd81a41a31822600f
```
> 从返回结果可知：pri-big int : 0de3d09c2ee9e4c34e47a68edea0ebec6386e9477e6b5c389ff5bfbe8dd34a53为我们需要得到的私钥转换格式


<h6 id='mulu3'> </h6>

#### 1.3 base58转换私钥格式2 [返回目录](#mulu)

* 指令
   * 注意：此时需要加上0x,如：0x0de3d09c2ee9e4c34e47a68edea0ebec6386e9477e6b5c389ff5bfbe8dd34a53
```
./cmdWallet --pri-tf 0x0de3d09c2ee9e4c34e47a68edea0ebec6386e9477e6b5c389ff5bfbe8dd34a53
```
* 返回结果
```
address : a49c22485d140e7c725a9d40ce801d19dbb88784
pri-base58 : wDnHJb3kRV7YnUojQ6sjYnfbe93vK1YVCHHPV71GAcA
pri-big int : 0de3d09c2ee9e4c34e47a68edea0ebec6386e9477e6b5c389ff5bfbe8dd34a53
public address : cd4846e7f5ab2d29e85e033f89cb7000a49bd223ca9fd5df5ef7c162740a7cb1336006807d5e2b8d1c6760922e7399e8ffd3261a16f4c33dd81a41a31822600f
```
> 从返回结果可知：pri-base58 : wDnHJb3kRV7YnUojQ6sjYnfbe93vK1YVCHHPV71GAcA为我们需要得到的私钥转换后的格式


<h6 id='mulu4'> </h6>

### 2. 离线钱包的使用   [返回目录](#mulu)

* 投票交易请参照: [BaerChain-投票交易(vote)](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8A%95%E7%A5%A8%E4%BA%A4%E6%98%93-vote)
* 转账交易请参照: [BaerChain-转账交易(brcTranscation)](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation)
* 挂单交易请参照: [BaerChain-挂单交易(pendingOrder)](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8C%82%E5%8D%95%E4%BA%A4%E6%98%93-pendingOrder)
* 撤单交易请参照: [BaerChain-撤单交易(cancelPendingOrder)](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%92%A4%E5%8D%95%E4%BA%A4%E6%98%93-cancelPendingOrder)
* 领取收益请参照: [BaerChain-领取收益(get_received)](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E9%A2%86%E5%8F%96%E6%94%B6%E7%9B%8A-get_received)



<h6 id='mulu5'> </h6>

### 3. 新地址原理   [返回目录](#mulu)
#### 3.1 BearChain新地址生成原理

* 3.1.1 新地址是根据BearChain老地址通过hash base58编码生成
```
公式：newAddress =brc+base58(sha3(sha3(oldAddress))[0,4] + oldAddress)
```

* 3.1.2 说明：
```
(1). 先将 oldAddress 哈希两次，取hash值前4字节得到 ret_hash: sha3(sha3(oldAddress))[0,4]
(2). 再将 ret_hash 与oldAddress 拼接，然后将其base58 得到 ret_base58 = base58( ret_hash+ oldAddress)
(3). 最后与brc 拼接得到新地址　newAddress = brc + ret_base58
```

* 注意:
```
a.所有0x开头字符串，都是字节流转为16进制显示,不区分大小写。
b.在进行sha3之前，都需要先将0x开头字符串转为字节流。
c.在进行bas58编码前，需要将0x开头字符串转为字节流。
d.生成新地址格式，区分大小写。
```

<h6 id='mulu6'> </h6>

#### 3.2 新地址生成 示例
* 旧地址示例: oldAddress = 0xefee5b4be9ba66b2f371d305cd4e0788fa2c7661
```
(1). 旧地址 hash 2次：ret_hash2 = sha3(sha3(oldAddress))
    ret_hash2 转为16进制字符串为: 0x8ea9e0ad5c06c04aedf99ba8a964b02ab4692acf5acce21ccd76b4fcbba48e4c
(2). 截取ret_hash2的前4字节:
	hashPrefix = 0x8ea9e0ad
(3). 旧地址2次hash 与旧地址拼接: hash_oldAddress = hashPrefix + oldAddress
	hash_oldAddress = 0x8ea9e0adefee5b4be9ba66b2f371d305cd4e0788fa2c7661
(4). 新地址: newAddress , 将字符串“brc”与拼接后的地址(hash_oldAddress)的bese58编码字符串(hash_oldAddress_base58) 拼接得到新地址
	newAddress = “brc”+base58(hash_oldAddress)
	newAddress = "brcE1LTYgazkmryZPpiDErSQBnBgcTpdJL2t"
```

<h6 id='mulu7'> </h6>

#### 3.3 新地址转旧地址+校验 示例   [返回目录](#mulu)
* 新地址: newAddress = "brcE1LTYgazkmryZPpiDErSQBnBgcTpdJL2t"
```
(1). 拆分“brc”与base58编码得到:
	prefix="brc"
	hash_oldAddress_base58 = "E1LTYgazkmryZPpiDErSQBnBgcTpdJL2t"
(2). base58反编码得到: hash_oldAddress = from_base58(hash_oldAddress_base58)
	hash_oldAddress = 0x8ea9e0adefee5b4be9ba66b2f371d305cd4e0788fa2c7661
(３). 拆分 hash_oldAddress 得到: 旧地址hash两次值的前4字节和旧地址
	hash28= 0x8ea9e0ad
	oldAddress = 0xefee5b4be9ba66b2f371d305cd4e0788fa2c7661
(4). 校验地址正确性：
        将得到的oldAddress hash两次 : check_hash = sha3(sha3(oldAddress))
		check_hash = 0x8ea9e0ad5c06c04aedf99ba8a964b02ab4692acf5acce21ccd76b4fcbba48e4c
		取check_hash前4字节与第二部得到的hash28比较
		check_hash == hash28
		新地址合法,　得到旧地址 oldAddress=0xefee5b4be9ba66b2f371d305cd4e0788fa2c7661
```













