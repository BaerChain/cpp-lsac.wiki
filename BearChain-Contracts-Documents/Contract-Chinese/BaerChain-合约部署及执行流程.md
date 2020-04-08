<h6 id='mulu'> </h6>

## ERC20代币合约部署与执行

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%88%E7%BA%A6)

### [目录]()
#### [1 ERC20代币合约部署](#mulu1)
* [1.1 ERC20代币合约准备](#mulu1)
* [1.2 获取合约二进制文件和ABI接口](#mulu2)
* [1.3 部署合约](#mulu3)

#### [2. 执行合约](#mulu4)
#### [3. 智能合约ABI说明](#mulu5)
#### [4. 合约ABI分析使用](#mulu6)
* [4.1 构造函数ABI](#mulu6)
* [4.2 事件ABI](#mulu7)
* [4.3 传入参数的查询接口ABI](#mulu8)
* [4.4 无传入参数的查询接口ABI](#mulu9)
* [4.5 交易接口ABI](#mulu10)

#### [5. 交易接口和查询接口汇总](#mulu11)
#### [6. 交易接口签名执行交易](#mulu12)
#### [7. 查询接口说明](#mulu13)
#### [8. 调用brc_call方法进行查询](#mulu14)


<h6 id='mulu1'> </h6>

#### 1. ERC20合约部署  [返回目录](#mulu)
* 1.1 ERC20合约准备
   * 备注：本合约主要用于参考指导，实际发行ERC20代币合约，请以实际数据为准
> 1). 安全库合约请参考[SafeMath.sol](https://github.com/BaerChain/cpp-lsac/wiki/SafeMath)

> 2). ERC20合约请参考[ERC20.sol](https://github.com/BaerChain/cpp-lsac/wiki/ERC20)

> 3). 测试发行代币合约请参考[TestToken.sol](https://github.com/BaerChain/cpp-lsac/wiki/TestToken)

<h6 id='mulu2'> </h6>

* 1.2 获取合约二进制文件和ABI接口   [返回目录](#mulu)
   * 由于在线编辑器的可视性和可调试性，在这里介绍其方法
   * 可在在线编辑器[remix](http://remix.ethereum.org)，编译得到ABI接口和合约的二进制代码
   * 注意：在编译TestToken的时候，需要在部署合约的时候传入，你的代币名称、符号、精度、以及发行代币的数量,具体请查看上述合约ERC20.sol及TestToken.sol的功能及描述，本测试币输入为：
   ```
   _name        : TestERC20Token
   _symbol      : TET
   _decimals    : 8
   _titalSupply : 20000
   ```
   * 编译部署得到的[ABI](https://github.com/BaerChain/cpp-lsac/wiki/ABI),二进制文件[Bytecode](https://github.com/BaerChain/cpp-lsac/wiki/Bytecode)

<h6 id='mulu3'> </h6>

* 1.3 部署合约   [返回目录](#mulu)
   * 部署合约TestToken.sol, json文件为[deContract.json](https://github.com/BaerChain/cpp-lsac/wiki/deContract) 
   * 将上述得到的合约二进制文件"contract":""字段，如deContract.json文件所示
   * deContract.json参数说明
     ```
     from     : [40个字节] 部署合约时为合约部署者地址，执行合约时为调用合约者的地址
     to       : [40个字节] 部署合约时填0或者空，执行合约时为合约地址
     value    : 数值,默认为0
     data     : 数组结构
                > type     : 数值为5表示部署合约，数值为6表示调用合约
                > contract : 方法签名和编码参数的哈希值，即部署合约和执行合约时的input的内容
     chainId  : 链ID，需和创世chainId一致
     nonce    : 每次部署和执行合约后需要+1
     gas      : 为交易执行提供的 gas 整数
     gasPrice : 用于每一个支付 gas 的 gasPrice 整数
     keys     : 交易签名的私钥，即部署合约时为部署合约者私钥，调用合约时为调用合约者私钥
     ```  
   * 编译目录下执行 获取cmdWallet 执行文件
   ```
   cd cpp-lsac/build : 进入目录
   cmake ..          : 执行指令
   make              : 执行指令   
   cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
   ```
   * 执行指令，部署合约   [返回目录](#mulu)
   ```
   ./cmdWallet -j deContract.json -s 127.0.0.1:8081
   ```
   * 返回结果
   ```
   {
	"id": 1,
	"jsonrpc": "2.0",
	"result": "0x4b1ea38a5ec21fde14cbf61fd92a7febf50589a8acdf6b455ecae75166962d66"
   }
   ```
   * 根据返回hash,查询合约地址
   ```
   curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x4b1ea38a5ec21fde14cbf61fd92a7febf50589a8acdf6b455ecae75166962d66"],"id":1}' http://127.0.0.1:8081
   ```
   * 返回结果   [返回目录](#mulu)
```
 {
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "blockHash": "0xe74f729f1b70243bc5c690d80bd79804f6c4ff7f6a48180ba68e391f3822c1ee",
        "blockNumber": 5211561,
        "contractAddress": "0x709fb7a8e70b09bff61f7b0688f33de718ef6a10",
        "cumulativeGasUsed": "0x190eba",
        "from": "0x84db59804e311bdb6806cce6f82c4038b60456a1",
        "gasUsed": "0x190eba",
        "logs": [],
        "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "status": "1",
        "to": "0x0000000000000000000000000000000000000000",
        "transactionHash": "0x4b1ea38a5ec21fde14cbf61fd92a7febf50589a8acdf6b455ecae75166962d66",
        "transactionIndex": 0
    }
}
```
   * "contractAddress": "0x709fb7a8e70b09bff61f7b0688f33de718ef6a10"，可得到合约地址。


<h6 id='mulu4'> </h6>

#### 2. 执行合约   [返回目录](#mulu)
* 执行合约的json文件为[exContract.json](https://github.com/BaerChain/cpp-lsac/wiki/exContract)
   * 将上述得到的合约地址放入exContract.json文件的to字段
   * exContract.json参数说明
     ```
     from     : [40个字节] 部署合约时为合约部署者地址，执行合约时为调用合约者的地址
     to       : [40个字节] 部署合约时填0或者空，执行合约时为合约地址
     value    : 数值,默认为0
     data     : 数组结构
                > type     : 数值为5表示部署合约，数值为6表示调用合约
                > contract : 方法签名和编码参数的哈希值，即部署合约和执行合约时的input的内容
     chainId  : 链ID，需和创世chainId一致
     nonce    : 每次部署和执行合约后需要+1
     gas      : 为交易执行提供的 gas 整数
     gasPrice : 用于每一个支付 gas 的 gasPrice 整数
     ```
* 编译目录下执行 获取cmdWallet 执行文件
```
cd cpp-lsac/build : 进入目录
cmake ..          : 执行指令
make              : 执行指令  
cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
```
* 执行合约
   * 本次测试transfer转账函数（转账最小单位1000给地址0xe523e7c59a0725afd08bc9751c89eed6f8e16dec）
```
./cmdWallet -j exContract.json -s 127.0.0.1:8081
```
* 返回结果
```
{
   "id": 1,
   "jsonrpc": "2.0",
   "result": "0xdf4307f0fc67ba8f04c6c0153a4610c2c636e1f472359e8931a6994043a4306c"
}
```
* 根据返回hash,查询合约地址   [返回目录](#mulu)
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0xdf4307f0fc67ba8f04c6c0153a4610c2c636e1f472359e8931a6994043a4306c"],"id":1}' http://127.0.0.1:8081
```

* 返回结果
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "blockHash": "0x9b9a0387e912bf1b56250473be2c22544f872f7b722d7a92daae599214d1c79a",
        "blockNumber": 5211838,
        "contractAddress": "0xf74444fd4868b6334ec5341cdc4ed8a1a247e6e3",
        "cumulativeGasUsed": "0xc8af",
        "from": "0x84db59804e311bdb6806cce6f82c4038b60456a1",
        "gasUsed": "0xc8af",
        "logs": [
            {
                "address": "0x709fb7a8e70b09bff61f7b0688f33de718ef6a10",
                "blockHash": "0x9b9a0387e912bf1b56250473be2c22544f872f7b722d7a92daae599214d1c79a",
                "blockNumber": 5211838,
                "data": "0x00000000000000000000000000000000000000000000000000000000000003e8",
                "logIndex": 0,
                "polarity": false,
                "topics": [
                    "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
                    "0x000000000000000000000000e79fead329b69540142fabd881099c04424cc49f",
                    "0x000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec"
                ],
                "transactionHash": "0xdf4307f0fc67ba8f04c6c0153a4610c2c636e1f472359e8931a6994043a4306c",
                "transactionIndex": 0,
                "type": "mined"
            }
        ],
        "logsBloom": "0x00000000000000000000000001800000000000000000000000000000000000000200000200000000000000000000000000000000000000000000000000000000000000000000000000000008000000000000000000000000000000000000008200000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000000000000000000000102000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "status": "1",
        "to": "0x709fb7a8e70b09bff61f7b0688f33de718ef6a10",
        "transactionHash": "0xdf4307f0fc67ba8f04c6c0153a4610c2c636e1f472359e8931a6994043a4306c",
        "transactionIndex": 0
    }
}
```
> 由返回结果可以看到执行转账transfer成功的logs


<h6 id='mulu5'> </h6>

#### 3. 智能合约ABI说明   [返回目录](#mulu)
* 3.1 说明: 智能合约 ABI 用一个数组表示，其中会包含多个用 JSON 格式表示的 Function 或 Event.

* 3.1.1 Function 说明
   * 一般为 7 个参数, 特定函数除外,如构造函数,后继会具体说明
```
(1) name   ：a string，function 名称
(2) type   ：a string，"function", "constructor", or "fallback"
(3) inputs ：an array，function 输入的参数，包含：
    (3.1) type         ：a string，参数的 data type(如: uint256)
    (3.2) internalType : a string,与(3.1)一致,表示同一个参数
    (3.3) name         ：a string，参数名
(4) outputs ：an array，function 的返回值，和 inputs 使用相同表示方式。如果沒有返回值可忽略，值为 []
(5) payable ：true，function 是否可收 Ether，预设为 false
(6) constant：true，function 不会改写区块链状态，会改写为false(注意:不是false表示不改写)
(7) stateMutability：a string，其值可能为以下其中之一："pure"（不会读写区块链状态）、"view"（只读不写区块链状态）、"payable" and "nonpayable"（会改区块链状态，且如可收 BRC 为 "payable"，反之为 "nonpayable"）
```

* 3.1.2 Event说明
   * 共有 4 个参数
```
(1) name: a string，event 的名称
(2) type: a string，always "event",即默认为"event"
(3) inputs: an array，输入参数，包含：
    (3.1) name: a string，参数名称
    (3.2) type: a string，参数的 data type(e.g. uint256)
    (3.3) internalType: 同(3.2)表示同一个参数
    (3.4) indexed: true，如果这个参数被定义为 indexed ，反之为 false
(4) anonymous: 如果 event 被定义为 anonymous(匿名)为true; 一般事件都会取名,默认为false
```

<h6 id='mulu6'> </h6>

#### 4. 合约ABI分析使用   [返回目录](#mulu)
* 获取ABI接口,如[合约ABI接口](), 由智能合约ABI说明可知生成合约的ABI是一个数组结构,以下将分析其中所含元素,且每个接口一定是public的

##### 4.1 构造函数ABI
* 备注:参数的internalType和type表示同一参数
* 4.1.1 分析ABI[0]
```
ABI[0] = {
	"inputs": [{
		"internalType": "string",
		"name": "_name",
		"type": "string"
	}, {
		"internalType": "string",
		"name": "_symbol",
		"type": "string"
	}, {
		"internalType": "uint8",
		"name": "_decimals",
		"type": "uint8"
	}, {
		"internalType": "uint256",
		"name": "_totalSupply",
		"type": "uint256"
	}],
	"payable": false,
	"stateMutability": "nonpayable",
	"type": "constructor"
}
```

* 4.1.2 分析说明
```
(1) "type": "constructor" 可知为一个构造函数
(2) "stateMutability": "nonpayable" 表示该函数不可接收链币BRC
(3) "payable": false, 表示该函数不可接收链币BRC,此时同stateMutability
(4) "inputs"字段可以看出本构造函数传入了4个参数,参数的名称和类型对应为:
    "_name":"string", "_symbol":"string", "_symbol":"uint8", "_totalSupply":"uint256"
    即可知构造函数为:constructor(string _name, string _symbol, uint8 _symbol, _totalSupply uint256)
```

<h6 id='mulu7'> </h6>

##### 4.2 事件ABI   [返回目录](#mulu)
* 4.2.1 分析ABI[1]
```
ABI[1] = {
	"anonymous": false,
	"inputs": [{
		"indexed": true,
		"internalType": "address",
		"name": "owner",
		"type": "address"
	}, {
		"indexed": true,
		"internalType": "address",
		"name": "spender",
		"type": "address"
	}, {
		"indexed": false,
		"internalType": "uint256",
		"name": "value",
		"type": "uint256"
	}],
	"name": "Approval",
	"type": "event"
}
```

* 4.2.2 分析说明
```
(1) "type": "event" 可知为一个事件
(2) "name": "Approval" 可知事件的名称为Approval,即一个授权事件
(3) "anonymous": false 表示本事件不是匿名事件,由(2)可知
(4) "inputs" 可知本事件传入了3个参数,可知参数的名称类型定义为:
     "owner":"address", "spender":"address", "value":"uint256",且前面2个参数"indexed":true,
     可知事件为: event Approval(address indexed owner, address indexed spender, uint256 value)
```

<h6 id='mulu8'> </h6>

##### 4.3 传入参数的查询接口ABI   [返回目录](#mulu)
* 4.3.1 分析ABI[6]
```
ABI[6] = {
	"constant": true,
	"inputs": [{
		"internalType": "address",
		"name": "owner",
		"type": "address"
	}, {
		"internalType": "address",
		"name": "spender",
		"type": "address"
	}],
	"name": "allowance",
	"outputs": [{
		"internalType": "uint256",
		"name": "",
		"type": "uint256"
	}],
	"payable": false,
	"stateMutability": "view",
	"type": "function"
}
```

* 4.3.2 分析说明
```
(1) "type": "function", 表示为函数
(2) "stateMutability": "view", view表示读取, 说明该函数用于查询
(3) "payable": false, 表示该函数不可接收链币BRC
(4) "name": "allowance", 表示该函数的名称为allowance
(5) "constant": true, 表示该函数不会改写区块链状态
(6) "inputs" 可知该函数传入了2个参数, 且参数名称对应类型为"owner":"address", "spender":"address"
    可知该函数为: allowance(address owner, address spender)
(7) "outputs" 可知,该函数返回一个值, 该值的类型是一个uint256
```

* 4.3.3 由上可知本函数allowance(address owner, address spender)是查询一个地址给另一个地址授权的金额是多少,返回值uint256 即为授权的金额

<h6 id='mulu9'> </h6>

##### 4.4 无传入参数的查询接口ABI   [返回目录](#mulu)

* 4.4.1 分析ABI[11]
```
ABI[11]= {
	"constant": true,
	"inputs": [],
	"name": "decimals",
	"outputs": [{
		"internalType": "uint8",
		"name": "",
		"type": "uint8"
	}],
	"payable": false,
	"stateMutability": "view",
	"type": "function"
}
```

* 4.4.2 分析说明
```
(1) "type": "function", 表示为函数
(2) "stateMutability": "view", view表示读取, 说明该函数用于查询
(3) "payable": false, 表示该函数不可接收链币BRC
(4) "name": "decimals", 表示该函数的名称为decimals
(5) "constant": true, 表示该函数不会改写区块链状态
(6) "inputs": [],说明该函数无传入参数, 即该函数为: decimals()
(7) "outputs" 可知,该函数返回一个值, 该值的类型是一个uint8
```

* 4.4.3 由函数可知 decimals()为查询代币精度的函数

<h6 id='mulu10'> </h6>

##### 4.5 交易接口ABI   [返回目录](#mulu)

* 4.5.1 分析ABI[7]
```
ABI[7] = {
	"constant": false,
	"inputs": [{
		"internalType": "address",
		"name": "spender",
		"type": "address"
	}, {
		"internalType": "uint256",
		"name": "amount",
		"type": "uint256"
	}],
	"name": "approve",
	"outputs": [{
		"internalType": "bool",
		"name": "",
		"type": "bool"
	}],
	"payable": false,
	"stateMutability": "nonpayable",
	"type": "function"
}
```

* 4.5.2 分析说明
```
(1) "type": "function", 表示为函数
(2) "stateMutability": "nonpayable", 表示该函数不可接收链币BRC
(3) "payable": false, 表示该函数不可接收链币BRC, 此时同"stateMutability"
(4) "name": "approve", 表示该函数的名称为approve
(5) "constant": false, 表示该函数会改写区块链状态
(6) "inputs" 可知该函数传入了2个参数, 且参数名称对应类型为"spender":"address", "amount":"uint256"
    可知该函数为: approve(spender owner, uint256 amount)
(7) "outputs" 可知,该函数返回一个值, 该值的类型是一个bool类型
```

* 4.5.3 由本函数 approve(spender owner, uint256 amount)可知为合约的授权函数,即为地址owner授权使用的金额为amount,成功返回true


<h6 id='mulu11'> </h6>

##### 5. 交易接口和查询接口汇总   [返回目录](#mulu)
* 5.1 交易接口汇总
```
(1) approve(address spender, uint256 amount) 返回值bool
(2) transfer(address recipient, uint256 amount) 返回值bool
(3) transferFrom(address sender, address recipient, uint256 amount) 返回值bool
(4) pauseContractTransfer(bool _pause) 返回值bool, 参数_pause设置成功,则返回的bool与_pause相同
(5) burn(uint256 subValue) 无返回值
(6) increaseSupply(uint256 addValue) 无返回值
(7) changeContractOwner(address newOwner) 无返回值
```

* 5.2 查询接口汇总
```
(1) allowance(address owner, address spender) 返回值uint256
(2) balanceOf(address account) 返回值uint256
(3) decimals() 返回值uint8
(4) owner() 返回值address
(5) name() 返回值string
(6) paused() 返回值bool
(7) symbol() 返回值string
(8) totalSupply() uint256
```

<h6 id='mulu12'> </h6>

##### 6. 交易接口签名执行交易   [返回目录](#mulu)
* 6.1 数据组装说明
```
数据组装为: 固定字段,即函数签名的前4个字节 + 加上参数的编码数据,每个参数都需要补全64位
函数的签名前4个字节为:bytes4(keccak256(‘函数名(参数类型1,参数类型2…)’));
```
* 6.2 transfer转账示例
```
函数签名前4个字节 + 接受转账的地址(向左补全64位) + 转账金额(金额需要转换为16进制,再向左补全64位),如下:
(1) 函数签名前4个字节
    bytes4(keccak256('transfer(address,uint256)')) == 0xa9059cbb
(2) 接受转账的地址
    000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec
(3) 转账的金额
    0000000000000000000000000000000000000000000000000000000000002710
(1)+(2)+(3)
===>
data = 0xa9059cbb000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec0000000000000000000000000000000000000000000000000000000000002710
替换执行合约中的data数据即可
```

<h6 id='mulu13'> </h6>

##### 7. 查询接口说明   [返回目录](#mulu)
* 7.1 数据组装说明
```
数据组装为: 固定字段,即函数签名的前4个字节 + 加上参数的编码数据,每个参数都需要补全64位
函数的签名前4个字节为:bytes4(keccak256(‘函数名(参数类型1,参数类型2…)’));
```

* 7.2 balanceOf查询地址余额
```
函数签名前4个字节 + 查询地址(向左补全64位),如下:
(1) 函数签名前4个字节
    bytes4(keccak256('balanceOf(address)')) == 0x70a08231
(2) 查询地址
    000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec
(1)+(2)
===>
data = 0x70a08231000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec
```

* 7.3 symbol查询合约币符号
```
因为没有参数,即字段就为函数签名的前4个字节
bytes4(keccak256('symbol()')) == 0x95d89b41
===>
data = 0x95d89b41
```

<h6 id='mulu14'> </h6>

##### 8. 调用brc_call方法进行查询   [返回目录](#mulu)
* 8.1 查询余额示例
* 8.1.1 查询地址余额,由7.2可知查询地址e523e7c59a0725afd08bc9751c89eed6f8e16dec的签名数据为:0x70a08231000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec

* 8.1.2 故brc_call请求为
```
{
  "jsonrpc": "2.0",
  "method": "brc_call",
  "params": [
      {
          "from": "0xe79fead329b69540142fabd881099c04424cc49f",
          "to": "0x6bb313a31fb23dd97d73d02217af51a515db2f41",
          "data": "0x70a08231000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec"
      },
      "latest"
  ],
  "id": 1
}
```

* 8.1.3 参数说明
```
method : 方法名
params : 参数列表
       > from : 调用合约者地址
       > to   : 合约地址
       > data : 查询数据签名,此处为查询指定地址余额
       "latest": 表示查询最新区块的结果,也可以传区块号进行查询,如此时将"latest"改为"5707674",就可以得到此区块高度时该地址的余额
```

* 8.1.4 返回结果
```
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": "0x00000000000000000000000000000000000000000000000000470de4eb6d73ce"
}
```

* 8.1.5 参数说明
```
result : 此时为要查询地址的余额
由返回结果可知,该地址的余额为:470de4eb6d73ce,转换为10进制的:20000000199979982
```

---

* 8.2 查询代币名称示例
* 8.2.1 将上述data更换为"data": "0x06fdde03", 即
```
{
  "jsonrpc": "2.0",
  "method": "brc_call",
  "params": [
      {
          "from": "0xe79fead329b69540142fabd881099c04424cc49f",
          "to": "0x6bb313a31fb23dd97d73d02217af51a515db2f41",
          "data": "0x06fdde03"
      },
      "latest"
  ],
  "id": 1
}
```

* 8.2.2 返回结果
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000974657374546f6b656e0000000000000000000000000000000000000000000000"
}
```

* 8.2.3 字段解析
```
result可进行拆分为3个部分
0x0000000000000000000000000000000000000000000000000000000000000020
固定字段
+
0000000000000000000000000000000000000000000000000000000000000009
字符的长度,表示有9个字节(即9个字符)
+
74657374546f6b656e0000000000000000000000000000000000000000000000
2个数字表示一个字节,即截取的长度为9*2= 18,即74657374546f6b656e,转码的代币的名称为testToken
```




