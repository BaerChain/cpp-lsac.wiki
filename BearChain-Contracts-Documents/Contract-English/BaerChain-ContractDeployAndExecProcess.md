<h6 id='mulu'> </h6>

## ERC20 token contract deployment and execution

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%88%E7%BA%A6)

### [Dir]()
#### [1 ERC20 token contract deployment](#mulu1)
* [1.1 ERC20 token contract preparation](#mulu1)
* [1.2 Get contract binaries and ABI interface](#mulu2)
* [1.3 Deployment contract](#mulu3)

#### [2. Execute contract](#mulu4)
#### [3. Smart contract ABI description](#mulu5)
#### [4. Contract ABI analysis](#mulu6)
* [4.1 Constructor ABI](#mulu6)
* [4.2 Event ABI](#mulu7)
* [4.3 Query interface ABI of incoming parameters](#mulu8)
* [4.4 Query interface ABI without incoming parameters](#mulu9)
* [4.5 Trading Interface ABI](#mulu10)

#### [5. Transaction interface and query interface summary
](#mulu11)
#### [6. Transaction interface signature to execute transaction](#mulu12)
#### [7. Query interface description](#mulu13)
#### [8. Call the brc_call method to query](#mulu14)
---



<h6 id='mulu1'> </h6>

#### 1. ERC20 contract deployment  [Back Dir](#mulu)

* 1.1 ERC20 contract preparation
   * Remarks: This contract is mainly used for reference guidance, the actual issuance of ERC20 token contract, please refer to the actual data
  
> 1). Please refer to the security library contract[SafeMath.sol](https://github.com/BaerChain/cpp-lsac/wiki/SafeMath)

> 2). Please refer to ERC20 contract[ERC20.sol](https://github.com/BaerChain/cpp-lsac/wiki/ERC20)

> 3). Please refer to the test for issuing token contracts[TestToken.sol](https://github.com/BaerChain/cpp-lsac/wiki/TestToken)

<h6 id='mulu2'> </h6>

* 1.2 Get contract binaries and ABI interface   [Back Dir](#mulu)
   * Due to the visibility and debuggability of the online editor, the method is introduced here
   * Available in online editor[remix](http://remix.ethereum.org), Compile the binary code of ABI interface and contract
   * Note: When compiling TestToken, you need to pass in when deploying the contract. Your token name, symbol, precision, and the number of issued tokens. For details, please see the functions and descriptions of the above contracts ERC20.sol and TestToken.sol , The input of this test currency is:
   ```
   _name        : TestERC20Token
   _symbol      : TET
   _decimals    : 8
   _titalSupply : 20000
   ```
   * Compiled and deployed[ABI](https://github.com/BaerChain/cpp-lsac/wiki/ABI),binary file[Bytecode](https://github.com/BaerChain/cpp-lsac/wiki/Bytecode)

<h6 id='mulu3'> </h6>

* 1.3 Deployment contract   [Back Dir](#mulu)
   * Deployment contract TestToken.sol, The json file is[deContract.json](https://github.com/BaerChain/cpp-lsac/wiki/deContract)
   * The "contract": "" field of the contract binary file obtained above, as shown in the deContract.json file
   * deContract.json  parameter description
     ```
     from     : [40 bytes] The address of the contract deployer when the contract is deployed, and the address of the caller when the contract is executed
     to       : [40 bytes] Fill in 0 or empty when deploying the contract, and the contract address when executing the contract
     value    : Value, default is 0
     data     : Array structure
                > type     : A value of 5 means deploying a contract, a value of 6 means calling a contract
                > contract : The hash value of the method signature and encoding parameters, that is, the content of the input when deploying the contract and executing the contract
     chainId  : Chain ID, which must be the same as the creation chainId
     nonce    : Required after each deployment and execution of the contract +1
     gas      : Integer gas for transaction execution
     gasPrice : The gasPrice integer used for each gas payment
     keys     : The private key of the transaction signature, that is, the private key of the contractor when deploying the contract, and the private key of the contractor when calling the contract
     ```
   * Execute in the compilation directory, obtain the "cmdWallet" execution file
   ```
   cd cpp-lsac/build : Enter the directory
   cmake ..          : Execute instruction
   make              : Execute instruction
   cd cpp-lsac/build/wallet/cmdWallet : You can find the cmdWallet executable file just compiled in this directory
   ```
   * Execute instructions, deploy contracts   [Back Dir](#mulu)
   ```
   ./cmdWallet -j deContract.json -s 127.0.0.1:8081
   ```
   * Return result
   ```
   {
	"id": 1,
	"jsonrpc": "2.0",
	"result": "0x4b1ea38a5ec21fde14cbf61fd92a7febf50589a8acdf6b455ecae75166962d66"
   }
   ```
   * According to the returned hash, query the contract address
   ```
   curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x4b1ea38a5ec21fde14cbf61fd92a7febf50589a8acdf6b455ecae75166962d66"],"id":1}' http://127.0.0.1:8081
   ```
   * Return result   [Back Dir](#mulu)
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

#### 2. Execute contract   [Back Dir](#mulu)
* The contract execution json file is[exContract.json](https://github.com/BaerChain/cpp-lsac/wiki/exContract)
   * Put the contract address obtained above into the to field of the exContract.json file
   * exContract.json: parameter description
     ```
     from     : [40 bytes] The address of the contract deployer when the contract is deployed, and the address of the caller when the contract is executed
     to       : [40 bytes] Fill in 0 or empty when deploying the contract, and the contract address when executing the contract
     value    : Value, default is 0
     data     : Array structure
                > type     : A value of 5 means deploying a contract, a value of 6 means calling a contract
                > contract : The hash value of the method signature and encoding parameters, that is, the content of the input when deploying the contract and executing the contract
     chainId  : Chain ID, which must be the same as the creation chainId
     nonce    : +1 after each deployment and execution of the contract
     gas      : Integer gas for transaction execution
     gasPrice : The gasPrice integer used for each gas payment
     ```
*  Execute in the compilation directory, get cmdWallet execution file
```
cd cpp-lsac/build : Enter the directory
cmake ..          : Execute instruction
make              : Execute instruction
cd cpp-lsac/build/wallet/cmdWallet : You can find the cmdWallet executable file just compiled in this directory
```
* Execute contract
   * This test transfer function (the minimum unit of transfer is 1000 to the address 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec)
```
./cmdWallet -j exContract.json -s 127.0.0.1:8081
```
* Return result
```
{
   "id": 1,
   "jsonrpc": "2.0",
   "result": "0xdf4307f0fc67ba8f04c6c0153a4610c2c636e1f472359e8931a6994043a4306c"
}
```
* According to the returned hash, query the contract address   [Back Dir](#mulu)
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0xdf4307f0fc67ba8f04c6c0153a4610c2c636e1f472359e8931a6994043a4306c"],"id":1}' http://127.0.0.1:8081
```

* Return result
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
> From the returned results, you can see the logs of the successful transfer


<h6 id='mulu5'> </h6>

#### 3. Smart contract ABI description   [Back Dir](#mulu)
* 3.1 Explanation: The smart contract ABI is represented by an array, which will contain multiple Function or Event expressed in JSON format.


* 3.1.1 Function Explanation
   * It is generally 7 parameters, except for specific functions, such as the constructor, which will be explained later
```
(1) name   ：a string，function name
(2) type   ：a string，"function", "constructor", or "fallback"
(3) inputs ：an array，function input parameters, including：
    (3.1) type         ：a string，The data type of the parameter (e.g. uint256)
    (3.2) internalType : a string,Consistent with (3.1), indicating the same parameter
    (3.3) name         ：a string，parameter name
(4) outputs ：an array，the return value of function is expressed in the same way as inputs. If no return value can be ignored, the value is []
(5) payable ：true，whether function can receive Ether, the default is false
(6) constant：true，function will not rewrite the state of the blockchain, it will be rewritten to false (note: not false means not rewritten)
(7) stateMutability：a string，the value may be one of the following: "pure" (will not read or write the blockchain state), "view" (read-only and not write the blockchain state), "payable" and "nonpayable" (will change the blockchain Status, and if receivable BRC is "payable", otherwise it is "nonpayable")
```

* 3.1.2 Event description
   * There are 4 parameters in total
```
(1) name: a string，the name of the event
(2) type: a string，always "event", it defaults to "event"
(3) inputs: an array，function input parameters, including:
    (3.1) name: a string, parameter name
    (3.2) type: a string, parameter data type (e.g. Uint256)
    (3.3) internalType: Same (3.2) means the same parameter
    (3.4) indexed: true，if this parameter is defined as indexed, otherwise it is false
(4) anonymous: 如果 event 被定义为 anonymous(匿名)为true; 一般事件都会取名,默认为false
```

<h6 id='mulu6'> </h6>

#### 4. Contract ABI analysis   [Back Dir](#mulu)
* Obtain the ABI interface, such as [Contract ABI Interface] (). According to the description of the smart contract ABI, the ABI that generates the contract is an array structure. The following will analyze the elements contained in it, and each interface must be public

##### 4.1 Constructor ABI
* Remarks: The internalType and type of the parameter indicate the same parameter
* 4.1.1 Analyze ABI [0]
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

* 4.1.2 Analysis instructions
```
(1) "type": "constructor", known as a constructor
(2) "stateMutability": "nonpayable", indicates that the function cannot receive BRC
(3) "payable": false, it means that the function cannot receive BRC, and it is the same as stateMutability
(4) It can be seen from the "inputs" field that the constructor passed 4 parameters, and the name and type of the parameters correspond to:
    "_name":"string", "_symbol":"string", "_symbol":"uint8", "_totalSupply":"uint256"
    You can know that the constructor is:constructor(string _name, string _symbol, uint8 _symbol, _totalSupply uint256)
```

<h6 id='mulu7'> </h6>

##### 4.2 Event ABI   [Back Dir](#mulu)
* 4.2.1 Analysis of ABI [1]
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

* 4.2.2 Analysis instructions
```
(1) "type": "event", known as an event
(2) "name": "Approval", it can be known that the name of the event is Approval, that is, an authorized event
(3) "anonymous": false, indicates that this event is not an anonymous event, as can be seen from (2)
(4) "inputs" : It can be seen that 3 parameters are passed in this event, and the name type of the parameter is defined as:
     "owner":"address", "spender":"address", "value":"uint256",且前面2个参数"indexed":true,
     it can be seen that the event is: event Approval(address indexed owner, address indexed spender, uint256 value)
```

<h6 id='mulu8'> </h6>

##### 4.3 Query interface ABI of incoming parameters   [Back Dir](#mulu)
* 4.3.1 Analysis of ABI [6]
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

* 4.3.2 Analysis instructions
```
(1) "type": "function", expressed as a function
(2) "stateMutability": "view", view means read, indicating that the function is used for query
(3) "payable": false, indicates that the function cannot receive BRC
(4) "name": "allowance", indicates that the name of the function is "allowance"
(5) "constant": true, indicates that the function will not rewrite the blockchain state
(6) "inputs": It can be seen that the function has 2 parameters passed in, and the corresponding type of the parameter name is "owner":"address", "spender":"address"
    It can be seen that the function is: allowance(address owner, address spender)
(7) "outputs": It can be seen that the function returns a value, the type of the value is a uint256
```

* 4.3.3 It can be seen from the above that the function allowance (address owner, address spender) is to query the amount authorized by one address to another address, and the return value uint256 is the authorized amount

<h6 id='mulu9'> </h6>

##### 4.4 Query interface ABI without incoming parameters   [Back Dir](#mulu)

* 4.4.1 Analysis of ABI [11]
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

* 4.4.2 分析说Analysis instructions明
```
(1) "type": "function"  ==> Expressed as a function
(2) "stateMutability": "view" ==> view means read, indicating that the function is used for query
(3) "payable": false ==> Indicates that the function cannot receive BRC
(4) "name": "decimals" ==>  The name of the function is decimals
(5) "constant": true ==> Indicates that the function will not rewrite the blockchain state
(6) "inputs" ==> [], indicating that the function has no incoming parameters, ie the function is: decimals ()
(7) "outputs" ==> It can be seen that the function returns a value, the type of the value is a uint8
```

* 4.4.3 It can be known from the function that decimals () is a function to query the accuracy of tokens

<h6 id='mulu10'> </h6>

##### 4.5 Trading Interface ABI   [Back Dir](#mulu)

* 4.5.1 Analysis of ABI [7]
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

* 4.5.2 Analysis instructions
```
(1) "type": "function" ==> Expressed as a function
(2) "stateMutability": "nonpayable" ==>  Indicates that the function cannot receive BRC
(3) "payable": false ==>  It means that this function cannot receive BRC, which is the same as "stateMutability"
(4) "name": "approve" ==> The name of the function is approve
(5) "constant": false ==> Indicates that the function will rewrite the blockchain state
(6) "inputs" ==> It can be seen that the function has two parameters passed in, and the corresponding type of the parameter name is "spender":"address", "amount":"uint256"
    It can be seen that the function is: approve(spender owner, uint256 amount)
(7) "outputs" ==> It can be seen that the function returns a value, the type of the value is a bool type
```

* 4.5.3 This function approve (spender owner, uint256 amount) can be known as the contract authorization function, that is, the amount authorized for the address owner is amount, and returns true if successful


<h6 id='mulu11'> </h6>

##### 5. Transaction interface and query interface summary   [Back Dir](#mulu)
* 5.1 Transaction interface summary
```
(1) approve(address spender, uint256 amount)  ==> Return value bool
(2) transfer(address recipient, uint256 amount) ==> Return value bool
(3) transferFrom(address sender, address recipient, uint256 amount) ==> Return value bool
(4) pauseContractTransfer(bool _pause) ==> The return value bool, the parameter _pause is set successfully, then the returned bool is the same as _pause
(5) burn(uint256 subValue) ==> No return value
(6) increaseSupply(uint256 addValue) ==> No return value
(7) changeContractOwner(address newOwner) ==> No return value
```

* 5.2 查询接口汇总
```
(1) allowance(address owner, address spender) ==> Return value uint256
(2) balanceOf(address account) ==> Return value uint256
(3) decimals()    ==> Return value uint8
(4) owner()       ==> Return value address
(5) name()        ==> Return value string
(6) paused()      ==> Return value bool
(7) symbol()      ==> Return value string
(8) totalSupply() ==> Return value uint256
```

<h6 id='mulu12'> </h6>

##### 6. Transaction interface signature to execute transaction   [Back Dir](#mulu)
* 6.1 Data assembly instructions
```
(1) The data is assembled as: a fixed field, that is, the first 4 bytes of the function signature + the encoded data of the parameters, each parameter needs to be completed with 64 bits
(2) The first 4 bytes of the function's signature are: bytes4 (keccak256 (‘function name (parameter type 1, parameter type 2 ...)’));
```
* 6.2 Example of transfer
```
The first 4 bytes of the function signature + the address that accepts the transfer (filling 64 bits to the left) + the transfer amount (the amount needs to be converted to hexadecimal, and then fill the 64 bits to the left), as follows:
(1) The first 4 bytes of the function signature
    bytes4(keccak256('transfer(address,uint256)')) == 0xa9059cbb
(2) Address to accept transfer
    000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec
(3) Amount transferred
    0000000000000000000000000000000000000000000000000000000000002710
(1)+(2)+(3)
===>
data = 0xa9059cbb000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec0000000000000000000000000000000000000000000000000000000000002710
Just replace the data in the execution contract
```

<h6 id='mulu13'> </h6>

##### 7. Query interface description   [Back Dir](#mulu)
* 7.1 Data assembly instructions
```
The data is assembled as: a fixed field, that is, the first 4 bytes of the function signature + the encoded data of the parameters, each parameter needs to be completed with 64 bits
The first 4 bytes of the function's signature are: bytes4 (keccak256 (‘function name (parameter type 1, parameter type 2 ...)’));
```

* 7.2  Query address balance(balanceOf)
```
The first 4 bytes of the function signature + the query address (filling 64 bits to the left), as follows:
(1) The first 4 bytes of the function signature
    bytes4(keccak256('balanceOf(address)')) == 0x70a08231
(2) look for the address
    000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec
(1)+(2)
===>
data = 0x70a08231000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec
```

* 7.3 symbol query contract currency symbol
```
Because there are no parameters, the field is the first 4 bytes of the function signature
bytes4(keccak256('symbol()')) == 0x95d89b41
===>
data = 0x95d89b41
```

<h6 id='mulu14'> </h6>

##### 8. Call the brc_call method to query   [Back Dir](#mulu)
* 8.1.1 Check the balance of the address.From 7.2, the signature data of the query address e523e7c59a0725afd08bc9751c89eed6f8e16dec is 0x70a08231000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec

* 8.1.2 So the brc_call request is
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

* 8.1.3 Parameter Description
```
method : Method name
params : parameter list
       > from : Call contract address
       > to   : Contract address
       > data : Query data signature, here is to query the balance of the specified address
       "latest": Indicate the result of querying the latest block, you can also pass the block number to query, then change "latest" to "5707674", you can get the balance of the address at the height of this block
```

* 8.1.4 Return result
```
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": "0x00000000000000000000000000000000000000000000000000470de4eb6d73ce"
}
```

* 8.1.5 Parameter Description
```
result : This is the balance of the address to be queried
From the returned results, the balance of the address is: 470de4eb6d73ce, converted to decimal: 20000000199979982
```

* 8.2 Query token name example
* 8.2.1 Replace the above data with "data": "0x06fdde03", for example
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

* 8.2.2 Return result
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000974657374546f6b656e0000000000000000000000000000000000000000000000"
}
```

* 8.2.3 Field analysis
```
result can be split into 3 parts
0x0000000000000000000000000000000000000000000000000000000000000020
Fixed field
+
0000000000000000000000000000000000000000000000000000000000000009
The length of the character, indicating that there are 9 bytes (that is, 9 characters)
+
74657374546f6b656e0000000000000000000000000000000000000000000000
2 numbers represent one byte, that is, the intercepted length is 9 * 2 = 18, that is 74657374546f6b656e, and the name of the transcoded token is testToken
```