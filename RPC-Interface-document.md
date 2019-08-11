### Parsing serialized data
* require
```
'{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294e79fead329b69540142fabd881099c04424cc49f94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294e79fead329b69540142fabd881099c04424cc49f94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}'
```

* example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294e79fead329b69540142fabd881099c04424cc49f94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294e79fead329b69540142fabd881099c04424cc49f94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}' http://10.0.0.41:18545
```

* parameter description
```
method : Method name
params : Parameters, that is, serialized data to be parsed, must be serialized data for several identified custom transactions such as: 1. vote; 2. brcTranscation; 3. pending order; 4. cancelPending Order and receivingincome, and the rest are considered invalid data.
```
#### Return to the results, the following provide several examples, specific return to the actual prevailing

* Return result 1: if a single brcTranscation transfer transaction
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"to": "0xd0e89b32875f5a1d68ecbfb3995263adc3439bea",
		"transcation_numbers": "0x3b9aca00",
		"transcation_type": "0x2",
		"type": "0x2"
	}]
}
```
* Return result 2: If two brcTranscation transfers, more than one will be included.

```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"to": "0x042610e447c94ff0824b7aa89fab123930edc805",
		"transcation_numbers": "0x10000",
		"transcation_type": "0x2",
		"type": "0x2"
	}, {
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"to": "0xeee227766ba28fa6abc9ec8fea0c56188bbd54c5",
		"transcation_numbers": "0x10000",
		"transcation_type": "0x2",
		"type": "0x2"
	}]
}
```
* If it is pendingOrder transaction
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"buy_type": "0x1",
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"num": "0x2540be400",
		"price": "0x2540be400",
		"token_type": "0x1",
		"type": "0x1"
	}]
}
```

* If it's a vote transaction
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"to": "0xe79fead329b69540142fabd881099c04424cc49f",
		"type": "0x1",
		"vote_numbers": "0xa",
		"vote_type": "0x1"
	}]
}
```


### Get account information
* request：
```
{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params：["0xffe917db507e44e0a050227708f6af7ecf21790c","-1"]}
```

* example
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","-1"]}' http://10.0.0.41:18545
```

* submit parameters
```
method : method name, such as brc_getBalance
params : array structure, parameter list
         > array index 0 : account address, such as: 0 xffe917db507e44e0a050227708f6af7ecf21790c
         > array index 1 : Get the account balance of the latest block (default: -1)
```

* results 1
```
{
	"id": 9,
	"jsonrpc": "2.0",
	"result": {
		"Address": "0xe79fead329b69540142fabd881099c04424cc49f",
		"BRC": "0x95ed2e302a973e3ce0a1f00",
		"FBRC": "0x0",
		"FBalance": "0x0",
		"balance": "0x95ed2e302a973e3d9ef0024",
		"ballot": "0x0",
		"cookieinsummury": "0x0",
		"nonce": "0x3",
		"poll": "0x0",
		"vote": null
	}
}
```
* results 2
```
{
	"id": 22,
	"jsonrpc": "2.0",
	"result": {
		"Address": "0xe79fead329b69540142fabd881099c04424cc49f",
		"BRC": "0xa0ddd70e38900",
		"FBRC": "0x0",
		"FBalance": "0x0",
		"balance": "0xa4d88dd7129ac",
		"ballot": "0x1869e",
		"cookieinsummury": "0x681654",
		"nonce": "0x18",
		"poll": "0x1",
		"vote": [{
			"Address": "0xe79fead329b69540142fabd881099c04424cc49f",
			"vote_num": "0x1"
		}, {
			"Address": "0xdb1874c67cf3628690c795f0553e0e2904b02ffd",
			"vote_num": "0x2"
		}]
	}
}

* parameter description
```
Address     		: account Address, such as: 0 x042610e447c94ff0824b7aa89fab123930edc805
BRC         		: number of linked COINS owned by the account address
FBRC        		: number of blockchain COINS whose account address is frozen
FBalance    		: the number of fuel COINS whose account address has been frozen
balance     		: the number of fuel coinsowned by the account address
ballot      		: number of votes in a ballot from an account address
cookieinsummury		: block profit
poll        		: if the address is a campaign address, it is the number of votes cast for that account by another account
nonce       		: the number of times the transaction sender is recorded
vote        		: voteing situation
			> for null to say no vote
			> Where data is available, which addresses are recorded for voting
				> Address	: record the address of the voted person
				> vote_num  : Number of votes recorded for the voter
```

### Get block height
* request
```
{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}
```
* Instruction example
```
curl -d '{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}' http://10.0.0.41:18545
```

* Parameter Description
```
method : Method name, such as：brc_blockNumber
params : List of parameters, default is empty
```
* Return result
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": "0x10e1"
}
```
* Parameter Description
```
result : Current block height
```

### Get information about the specified block
* request
```
{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["17", true],"id":1}
```

* Instruction example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["17", true],"id":1}' http://10.0.0.41:18545
```

* Parameter Description
```
method : Method name,such as：brc_getBlockByNumber
params : Array structure, parameter list
         > Array subscript 0：block height，such as：17
         > Array subscript 1：Specify whether the return parameter contains transaction information. The default is true
```

* Return result 1 (In this case, there is a transfer transaction in this block, and other transactions are based on the actual situation.)

```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "author": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "extraData": "0xd68094302e392e302b2b33393431444c696e7578474e55",
        "gasLimit": "0x7ffffffffffffffffffff",
        "gasUsed": "0x5f94",
        "hash": "0xd0b053266ccf7c58c7abab01aa953eebe74da491ce926128395f048f37393a33",
        "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "miner": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "number": "0x11",
        "parentHash": "0xaff4daf0fec72152ff91ba28ff4081c70876c73753e729f2a1ab24273b0f2c38",
        "receiptsRoot": "0xdb5120eeb1b13c44d0ad6d20560f34c0e0768c97c72d8772b2d2eec542a64e98",
        "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
        "sign": "0xf0a136d6b1932a88c73a5dab2daa71b7455ef0a928ce8ccadf28443fb17d278247fd1074af3af935a92443b5d2a890a66ed903dfae92c1b2d1669dd7f16f1bc800",
        "size": "0x49",
        "stateRoot": "0x18afe55ec84319885d62a5dfac29343b593f5a94e936bf7b3e5be426d58d5020",
        "timestamp": "0x16c40c31b00",
        "totalDifficulty": "0x2400",
        "transactions": [
            {
                "baseGas": "0x5f94",
                "blockHash": "0xd0b053266ccf7c58c7abab01aa953eebe74da491ce926128395f048f37393a33",
                "blockNumber": "0x11",
                "txData": [
                    {
                        "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
                        "to": "0x042610e447c94ff0824b7aa89fab123930edc804",
                        "transcation_numbers": "0x989680",
                        "transcation_type": "0x2",
                        "type": "0x2"
                    }
                ],
                "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
                "gas": "0x138800",
                "gasPrice": "0xd",
                "hash": "0x64537b4a6f0071d2e1d79cb37d0f83bffd2afd86593e081ff74ab70af4d10dfe",
                "nonce": "0x0",
                "r": "0x85b9bb4e7b05c5614c1805503b099449e3c2c8585d25e3bf2dedfdb53977849e",
                "s": "0x3b576ed14b92ec3834124f3afe538788eca2133dec0ea41581310b9dd9f80f30",
                "to": "0x00000000000000000000000000000000766f7465",
                "transactionIndex": "0x0",
                "v": "0x1",
                "value": "0x0"
            }
        ],
        "transactionsRoot": "0xefa935b1319d82593467397b36eee59994d2dcd59d99a735fd2bbd352b36fef3",
        "uncles": []
    }
}

```
* Return result 2 (In this case, a contract is deployed for the block, and other transactions are based on the actual situation.)
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "author": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "extraData": "0xd68094302e392e302b2b33393431444c696e7578474e55",
        "gasLimit": "0x7ffffffffffffffffffff",
        "gasUsed": "0xece97",
        "hash": "0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",
        "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "miner": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "number": "0x3b3",
        "parentHash": "0xcd97d09b49b738a0e1433231a2f4eebf074d301f3abab9d9ccc8dc200f2b40f3",
        "receiptsRoot": "0x160afc4fc2f0e297ea6b85bdcd39a09925987273711420585c8f59b8c89efce9",
        "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
        "sign": "0xe12f76025793db343ebfb369bfe9573d498d765dd1037505c079c74adc4056036a8e87083b7acc79553326fee62f3f78a8b6212c06e722ae6a3302c3c9b3580a01",
        "size": "0x4c",
        "stateRoot": "0xa2678ad95ca029bb4e84aa5a8021c1daedd275c9bf70a3e2bb44564c3d391f8b",
        "timestamp": "0x16c41876cd0",
        "totalDifficulty": "0x76800",
        "transactions": [
            {
                "baseGas": "0x3f50c",
                "blockHash": "0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",
                "blockNumber": "0x3b3",
                "data": "6080604052604080519081016040528060018152602001600181525060076000820151816000015560
                208201518160010155505034801561003f57600080fd5b50336000806101000a81548173fffffffffffffffffff
                fffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff160217905550610cb2
                8061008f6000396000f30060806040526004361061011d576000357c01000000000000000000000000000000000
                00000000000000000000000900463ffffffff1680631a0f807f1461012257806321367521146101395780632758
                be03146101505780633a837603146101825780633b9eac4b146101c35780634e70b1dc146101ee5780635499dcd
                414610219578063598aaf8c146102305780635e46e5901461025b57806362a709f61461028d57806365b9b43114
                6102a45780638da5cb5b146102ec5780638fc9f64f14610343578063928607c21461035a57806393af578d14610
                371578063995e9228146103a0578063b18ba7f9146103ef578063b8dda9c71461043a578063c15bae841461047b
                578063d81e866e1461050b578063e71b8b9314610522575b600080fd5b34801561012e57600080fd5b506101376
                105b2565b005b34801561014557600080fd5b5061014e610678565b005b34801561015c57600080fd5b50610165
                6107b8565b604051808381526020018281526020019250505060405180910390f35b34801561018e57600080fd5
                b506101ad600480360381019080803590602001909291905050506107ca565b6040518082815260200191505060
                405180910390f35b3480156101cf57600080fd5b506101d86107e6565b604051808281526020019150506040518
                0910390f35b3480156101fa57600080fd5b506102036107ec565b60405180828152602001915050604051809103
                90f35b34801561022557600080fd5b5061022e6107f2565b005b34801561023c57600080fd5b506102456109ac5
                65b6040518082815260200191505060405180910390f35b34801561026757600080fd5b506102706109c7565b60
                4051808381526020018281526020019250505060405180910390f35b34801561029957600080fd5b506102a2610
                9d9565b005b3480156102b057600080fd5b506102cf60048036038101908080359060200190929190505050610a
                2b565b604051808381526020018281526020019250505060405180910390f35b3480156102f857600080fd5b506
                10301610a4f565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffff
                ffffffffffffffffffff16815260200191505060405180910390f35b34801561034f57600080fd5b50610358610
                a74565b005b34801561036657600080fd5b5061036f610a76565b005b34801561037d57600080fd5b5061038661
                0a78565b604051808215151515815260200191505060405180910390f35b3480156103ac57600080fd5b506103d
                56004803603810190808035906020019092919080359060200190929190505050610a8b565b6040518082151515
                15815260200191505060405180910390f35b3480156103fb57600080fd5b5061042460048036038101908080359
                06020019092919080359060200190929190505050610ab6565b6040518082815260200191505060405180910390
                f35b34801561044657600080fd5b5061046560048036038101908080359060200190929190505050610ad5565b6
                040518082815260200191505060405180910390f35b34801561048757600080fd5b50610490610aed565b604051
                8080602001828103825283818151815260200191508051906020019080838360005b838110156104d0578082015
                1818401526020810190506104b5565b50505050905090810190601f1680156104fd578082038051600183602003
                6101000a031916815260200191505b509250505060405180910390f35b34801561051757600080fd5b506105206
                10b8b565b005b34801561052e57600080fd5b50610537610be8565b604051808060200182810382528381815181
                5260200191508051906020019080838360005b8381101561057757808201518184015260208101905061055c565
                b50505050905090810190601f1680156105a45780820380516001836020036101000a031916815260200191505b
                509250505060405180910390f35b3373ffffffffffffffffffffffffffffffffffffffff1660008090549061010
                00a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffff
                ff16141515610676576040517f08c379a0000000000000000000000000000000000000000000000000000000008
                15260040180806020018281038252600d8152602001807f4974206e6f74206f776e657221000000000000000000
                0000000000000000000081525060200191505060405180910390fd5b565b3373fffffffffffffffffffffffffff
                fffffffffffff166000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffff
                ffffffffffffffffffffffffffffffffff1614151561073c576040517f08c379a00000000000000000000000000
                0000000000000000000000000000000815260040180806020018281038252600d8152602001807f4974206e6f74
                206f776e6572210000000000000000000000000000000000000081525060200191505060405180910390fd5b600
                06001541415156107b6576040517f08c379a0000000000000000000000000000000000000000000000000000000
                0081526004018080602001828103825260148152602001807f546865206e756d206973206e6f74207a65726f210
                0000000000000000000000081525060200191505060405180910390fd5b565b6009806000015490806001015490
                5082565b6000816001600082825401925050819055506001549050919050565b60025481565b60015481565b337
                3ffffffffffffffffffffffffffffffffffffffff166000809054906101000a900473ffffffffffffffffffffff
                ffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff161415156108b6576040517f08c37
                9a00000000000000000000000000000000000000000000000000000000081526004018080602001828103825260
                0d8152602001807f4974206e6f74206f776e6572210000000000000000000000000000000000000081525060200
                191505060405180910390fd5b6000600154141515610930576040517f08c379a000000000000000000000000000
                00000000000000000000000000000081526004018080602001828103825260148152602001807f546865206e756
                d206973206e6f74207a65726f2100000000000000000000000081525060200191505060405180910390fd5b6000
                6002541415156109aa576040517f08c379a00000000000000000000000000000000000000000000000000000000
                081526004018080602001828103825260118152602001807f54686520737472206973206e6f7420302100000000
                000000000000000000000081525060200191505060405180910390fd5b565b60006064600160008282540192505
                081905550600154905090565b60078060000154908060010154905082565b3373ffffffffffffffffffffffffff
                ffffffffffffff167f40c49945ba7d793e77baa3ead5e1b9af0cdbb91bf123e31ed75f038ed31ce47a600154604
                0518082815260200191505060405180910390a2565b600b60205280600052604060002060009150905080600001
                54908060010154905082565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1
                681565b565b565b600560009054906101000a900460ff1681565b600080600183859060020a9004169050600181
                14610aaa576000610aad565b60015b91505092915050565b6000818302600160008282540192505081905550600
                154905092915050565b60066020528060005260406000206000915090505481565b600380546001816001161561
                01000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600
                18160011615610100020316600290048015610b835780601f10610b585761010080835404028352916020019161
                0b83565b820191906000526020600020905b815481529060010190602001808311610b6657829003601f1682019
                15b505050505081565b3373ffffffffffffffffffffffffffffffffffffffff166000809054906101000a900473
                ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1614151
                5610be657600080fd5b565b60048054600181600116156101000203166002900480601f01602080910402602001
                6040519081016040528092919081815260200182805460018160011615610100020316600290048015610c7e578
                0601f10610c5357610100808354040283529160200191610c7e565b820191906000526020600020905b81548152
                9060010190602001808311610c6157829003601f168201915b5050505050815600a165627a7a7230582017b30dd
                08d7d56aa4c0dc95f4fa895b4017ae3993e58d1554e5f69bd57a4669a0029",
                "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
                "gas": "0x138800000",
                "gasPrice": "0x5",
                "hash": "0xab45b5f8b7fc89bcd01dc7b84e90f14286ceafe169245034e0cf456dffee3fe1",
                "nonce": "0x1",
                "r": "0x1c5349dcdc02225c4c51b88608e396014c0a8362150c6f62cf151fefafa7d4ea",
                "s": "0x6785a3adda26484f0a86113c7073364e6a6a12fa8e709c953bdd293b855e2e7e",
                "to": null,
                "transactionIndex": "0x0",
                "v": "0x0",
                "value": "0x0"
            }
        ],
        "transactionsRoot": "0x46307207d660424ae2919d7121b83352cfae8e29973aeddb44e935050632f1a6",
        "uncles": []
    }
}

```


* Parameter Description

```
author           : Block address
extraData        : extra information
gasLimit         : Block defined fuel limit
gasUsed          : The amount of fuel actually used by the block
hash             : hash
logsBloom        : Brown filter
miner            : Miner address
number           : Block height
parentHash       : Parent block hash
receiptsRoot     : Receipt hash
sha3Uncles       : Uncle block hash
sign             : Block signature
size             : Block size
stateRoot        : State hash
timestamp        : Block timestamp
totalDifficulty  : Total difficulty of the block
transactions     : Block contains transactions
        > baseGas: The fuel value actually consumed by this transaction
        > blockHash: Block hash of the block in which this transaction is located
        > blockNum: The block height of the block where this transaction is located
        > txData: Transaction content
             > from : Customize the transaction type of the transaction originator (same from the outer layer)
             > to : The transaction recipient of the custom transaction type (same as the outer to)
             > number: Number of transactions for custom transactions
             > type : Transaction Type
             > xxx_type: Other types in custom transaction types
        > data: If the transaction is a contract, the data field is the contract content.
        > from: Transaction promoter
        > gas: This transaction is expected to give a given fuel value
        > gasPrice: The actual fuel unit price of this transaction
        > hash: The hash value of this transaction
        > nonce: The number of transactions initiated by the transaction initiator, each time a transaction is initiated nonce+1
        > v : Transaction signature
        > r : Transaction signature
        > s : Transaction signature
        > to : Transaction recipient
        > value : The number of transactions, the number of custom transactions is 0
transactionsRoot : Block transaction total hash
uncles           : uncle block
```

#### results
* 1: If it is a transfer transaction, the following returns are normal, depending on the way the data is passed in at the time of the transaction.
> Returns Result 1 (The parsing results are as follows, depending on the data passed in at the time of the transaction)


```json
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "baseGas": "0x5f94",
        "blockHash": "0xd0b053266ccf7c58c7abab01aa953eebe74da491ce926128395f048f37393a33",
        "blockNumber": "0x11",
        "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "gas": "0x138800",
        "gasPrice": "0xd",
        "hash": "0x64537b4a6f0071d2e1d79cb37d0f83bffd2afd86593e081ff74ab70af4d10dfe",
        "nonce": "0x0",
        "to": "0x00000000000000000000000000000000766f7465",
        "transactionIndex": "0x0",
        "txData": [
            {
                "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
                "to": "0x042610e447c94ff0824b7aa89fab123930edc804",
                "transcation_numbers": "0x989680",
                "transcation_type": "0x2",
                "type": "0x2"
            }
        ],
        "value": "0x0"
    }
}

```
> results 2
```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5208",
		"blockHash": "0x79e7356e67c84747cff0ed8c77827a54a6ad07bdfc34267b45529a6f2ed49e35",
		"blockNumber": "0x239",
		"data": "",
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"gas": "0x13880",
		"gasPrice": "0x1388",
		"hash": "0x23bf87bb9bea396be485decff41c1fb780eede4daaec5ad0072a2ca0fc624851",
		"nonce": "0x2",
		"to": "0x042610e447c94ff0824b7aa89fab123930edc805",
		"transactionIndex": "0x0",
		"value": "0x100000"
	}
}
```
> result 3, batch transfers (at this point the data of txData contains the data of the batch transfers)

```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x6c20",
		"blockHash": "0x74e443ee07ebf4fe843d429743f9c0740b4870179c083520eedb001e6a2e74e9",
		"blockNumber": "0x4c9",
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"gas": "0x138080",
		"gasPrice": "0x5",
		"hash": "0x6d33501669026aad57330b955e15ec7b7289f4eecb08e8c20afcec5a4bba3e98",
		"nonce": "0x9",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"txData": [{
			"from": "0xe79fead329b69540142fabd881099c04424cc49f",
			"to": "0x042610e447c94ff0824b7aa89fab123930edc805",
			"transcation_numbers": "0x10000",
			"transcation_type": "0x2",
			"type": "0x2"
		}, {
			"from": "0xe79fead329b69540142fabd881099c04424cc49f",
			"to": "0xeee227766ba28fa6abc9ec8fea0c56188bbd54c5",
			"transcation_numbers": "0x10000",
			"transcation_type": "0x2",
			"type": "0x2"
		}],
		"value": "0x0"
	}
}
```

* 2: If it's a vote voting transaction
> results
```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5ec8",
		"blockHash": "0x16e54426a598e4826c832c846cfea44463f5cb4d5b29a48a25139acec899c75c",
		"blockNumber": "0x1f4",
		"from": "0x8421d3e78207fe8df725dc269477a577f007de28",
		"gas": "0x13880",
		"gasPrice": "0x5",
		"hash": "0x891ce6962d43b7f0bd03f7e5fab85d63ae4253f45ce016577d566b99a2ae9776",
		"nonce": "0xdb",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x7",
		"txData": [{
			"from": "0x8421d3e78207fe8df725dc269477a577f007de28",
			"to": "0x8421d3e78207fe8df725dc269477a577f007de28",
			"type": "0x1",
			"vote_numbers": "0x2",
			"vote_type": "0x1"
		}],
		"value": "0x0"
	}
}
```
> Note: This example is "vote_type", "0x1" means to buy tickets, "vote_numbers", "0x2" means to buy two tickets in this transaction. The specific return data is based on the actual transaction.


* 3: If it is a pendingOrder transaction
> results
```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5ad0",
		"blockHash": "0xb68c1b9f3aabce057d999bd2e1d5eae24e5c2865098897d2d93216035b6a9598",
		"blockNumber": "0x344",
		"from": "0x695193772208fb21b8cae0096ddea871d74e82cb",
		"gas": "0x13880",
		"gasPrice": "0xd",
		"hash": "0xf5e7d9d185a2dfdb9b210c8bf4bf6b26cf11103b622bd2cb0733b35e67817c86",
		"nonce": "0x1c0",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x2",
		"txData": [{
			"buy_type": "0x0",
			"from": "0x695193772208fb21b8cae0096ddea871d74e82cb",
			"num": "0x0",
			"price": "0x5f5e100",
			"token_type": "0x1",
			"type": "0x2"
		}],
		"value": "0x0"
	}
}
```
> Note: This is listed as a bill of lading, the market price ("buy_type": "0x0") buy ("type": "0x2") cookie ("token_type": "0x1"), the specific bill of lading transactions are based on the actual return data.

* 4: If it is a cancel pendingOrder transaction
> results
```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5c20",
		"blockHash": "0x78b2428d212a3a3d7cc992d8de3bf4e0b01ec28da0e6558f3748f5fe4fc2d0d5",
		"blockNumber": "0x722",
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"gas": "0x13880",
		"gasPrice": "0x5",
		"hash": "0x89bddcfd1f5827bfc88d2621950db22eae7db582ddbb85a81348b9cbb12f9b15",
		"nonce": "0xd",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"txData": [{
			"hash": "0x7472218948e9dae7ca7f96335af08574d85e7a4dbc33b79d5cc0a515e82257d0",
			"type": "0x4"
		}],
		"value": "0x0"
	}
}
```

* 5: If it is a deployment contract
> results
```
{
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x1f508",
		"blockHash": "0x1712892b88b0c5334d76465b890ea19f6fda60dcb4729b036a1e3cc982d15a98",
		"blockNumber": "0x5c",
		"data": "608060405234801561001057600080fd5b50336000806101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff1602179055506040805190810160405280600c81526020017f48656c6c6f20576f726c642100000000000000000000000000000000000000008152506001908051906020019061009c9291906100a2565b50610147565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f106100e357805160ff1916838001178555610111565b82800160010185558215610111579182015b828111156101105782518255916020019190600101906100f5565b5b50905061011e9190610122565b5090565b61014491905b80821115610140576000816000905550600101610128565b5090565b90565b61035a806101566000396000f300608060405260043610610057576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806345653a6d1461005c5780638da5cb5b14610073578063c15bae84146100ca575b600080fd5b34801561006857600080fd5b5061007161015a565b005b34801561007f57600080fd5b5061008861026b565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200191505060405180910390f35b3480156100d657600080fd5b506100df610290565b6040518080602001828103825283818151815260200191508051906020019080838360005b8381101561011f578082015181840152602081019050610104565b50505050905090810190601f16801561014c5780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b7f0df29a50b04a74cb4f41000f60d3d0f03a368c07e08d1ed2989948c1fc7ae5086000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff166001604051808373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020018060200182810382528381815460018160011615610100020316600290048152602001915080546001816001161561010002031660029004801561025a5780601f1061022f5761010080835404028352916020019161025a565b820191906000526020600020905b81548152906001019060200180831161023d57829003601f168201915b5050935050505060405180910390a1565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b60018054600181600116156101000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600181600116156101000203166002900480156103265780601f106102fb57610100808354040283529160200191610326565b820191906000526020600020905b81548152906001019060200180831161030957829003601f168201915b5050505050815600a165627a7a72305820d16c029b297c3c5b55d646346b9631ec5b4d4aa54c3d127b0987060ab15622520029",
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"gas": "0x1388000",
		"gasPrice": "0x5",
		"hash": "0xe4bcc834daa1dfc2fa071af85deb7fa36c129e623bbbf86785e51c595f328a4c",
		"nonce": "0x3",
		"to": null,
		"transactionIndex": "0x0",
		"value": "0x0"
	}
}
```
> Note: Data is the binary file of the contract at this time, that is, the input data of the deployment contract.


* 6: If the contract is executed

```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5318",
		"blockHash": "0x82c0f8263baaffeee7729d814450c51ed6bd18df1bc032c8ec59a18fd1fb0ff7",
		"blockNumber": "0x67",
		"data": "45653a6d",
		"from": "0xe79fead329b69540142fabd881099c04424cc49f",
		"gas": "0x138800",
		"gasPrice": "0x5",
		"hash": "0xac169bdee78a361a314e6011bc060e25e2ca36f751dee3b6891ea08a77f4315b",
		"nonce": "0x4",
		"to": "0x1743fbbfbdb1c83a74b069142d76263ab8e4c611",
		"transactionIndex": "0x0",
		"value": "0x0"
	}
}
```
> Note: Data is serialized data for functions and their parameters, i.e. input data for executing contract functions.



* Parameter Description
```
baseGas        : gas base quantity
blockHash        : block hash
blockNumber      : block height
from             : Transaction promoter
gas             : Afferent quantity
gasPrice             : Unit price
hash             : Transaction hash
nonce            : Number of transactions
to               : Transaction recipient
transactionIndex : Transaction number in the block
txData			 : Transaction content            
data			 : If the transaction is a contract, the data field is the contract content; if blank, it is a transfer transaction in the above way.. 
```
### Blocking blocks by block hashing
* request
```
{"jsonrpc":"2.0","method":"brc_getBlockByHash","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",true],"id":17}
```

* Instruction example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockByHash","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",true],"id":17}' http://10.0.0.41:18545
```

* Parameter Description
```
method : Method name,such as：brc_getBlockByHash
params : Array structure, parameter list
         > Array subscript 0: block hash,such as：0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a
         > Array subscript 1: Specify whether the return parameter contains transaction information. The default is: true
```

* Return result 1 (This case is a transfer transaction, other transactions are based on actual return)
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "author": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "extraData": "0xd68094302e392e302b2b33393431444c696e7578474e55",
        "gasLimit": "0x7ffffffffffffffffffff",
        "gasUsed": "0x5f94",
        "hash": "0xd0b053266ccf7c58c7abab01aa953eebe74da491ce926128395f048f37393a33",
        "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "miner": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "number": "0x11",
        "parentHash": "0xaff4daf0fec72152ff91ba28ff4081c70876c73753e729f2a1ab24273b0f2c38",
        "receiptsRoot": "0xdb5120eeb1b13c44d0ad6d20560f34c0e0768c97c72d8772b2d2eec542a64e98",
        "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
        "sign": "0xf0a136d6b1932a88c73a5dab2daa71b7455ef0a928ce8ccadf28443fb17d278247fd1074af3af935a92443b5d2a890a66ed903dfae92c1b2d1669dd7f16f1bc800",
        "size": "0x49",
        "stateRoot": "0x18afe55ec84319885d62a5dfac29343b593f5a94e936bf7b3e5be426d58d5020",
        "timestamp": "0x16c40c31b00",
        "totalDifficulty": "0x2400",
        "transactions": [
            {
                "baseGas": "0x5f94",
                "blockHash": "0xd0b053266ccf7c58c7abab01aa953eebe74da491ce926128395f048f37393a33",
                "blockNumber": "0x11",
                "data": [
                    {
                        "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
                        "to": "0x042610e447c94ff0824b7aa89fab123930edc804",
                        "transcation_numbers": "0x989680",
                        "transcation_type": "0x2",
                        "type": "0x2"
                    }
                ],
                "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
                "gas": "0x138800",
                "gasPrice": "0xd",
                "hash": "0x64537b4a6f0071d2e1d79cb37d0f83bffd2afd86593e081ff74ab70af4d10dfe",
                "nonce": "0x0",
                "r": "0x85b9bb4e7b05c5614c1805503b099449e3c2c8585d25e3bf2dedfdb53977849e",
                "s": "0x3b576ed14b92ec3834124f3afe538788eca2133dec0ea41581310b9dd9f80f30",
                "to": "0x00000000000000000000000000000000766f7465",
                "transactionIndex": "0x0",
                "v": "0x1",
                "value": "0x0"
            }
        ],
        "transactionsRoot": "0xefa935b1319d82593467397b36eee59994d2dcd59d99a735fd2bbd352b36fef3",
        "uncles": []
    }
}

```
* Return result 2 (In this case, the deployment contract, other transactions are based on actual return)

```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "author": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "extraData": "0xd68094302e392e302b2b33393431444c696e7578474e55",
        "gasLimit": "0x7ffffffffffffffffffff",
        "gasUsed": "0xece97",
        "hash": "0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",
        "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "miner": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "number": "0x3b3",
        "parentHash": "0xcd97d09b49b738a0e1433231a2f4eebf074d301f3abab9d9ccc8dc200f2b40f3",
        "receiptsRoot": "0x160afc4fc2f0e297ea6b85bdcd39a09925987273711420585c8f59b8c89efce9",
        "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
        "sign": "0xe12f76025793db343ebfb369bfe9573d498d765dd1037505c079c74adc4056036a8e87083b7acc79553326fee62f3f78a8b6212c06e722ae6a3302c3c9b3580a01",
        "size": "0x4c",
        "stateRoot": "0xa2678ad95ca029bb4e84aa5a8021c1daedd275c9bf70a3e2bb44564c3d391f8b",
        "timestamp": "0x16c41876cd0",
        "totalDifficulty": "0x76800",
        "transactions": [
            {
                "baseGas": "0x3f50c",
                "blockHash": "0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",
                "blockNumber": "0x3b3",
                "data": "6080604052604080519081016040528060018152602001600181525060076000820151816000015560
                208201518160010155505034801561003f57600080fd5b50336000806101000a81548173fffffffffffffffffff
                fffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff160217905550610cb2
                8061008f6000396000f30060806040526004361061011d576000357c01000000000000000000000000000000000
                00000000000000000000000900463ffffffff1680631a0f807f1461012257806321367521146101395780632758
                be03146101505780633a837603146101825780633b9eac4b146101c35780634e70b1dc146101ee5780635499dcd
                414610219578063598aaf8c146102305780635e46e5901461025b57806362a709f61461028d57806365b9b43114
                6102a45780638da5cb5b146102ec5780638fc9f64f14610343578063928607c21461035a57806393af578d14610
                371578063995e9228146103a0578063b18ba7f9146103ef578063b8dda9c71461043a578063c15bae841461047b
                578063d81e866e1461050b578063e71b8b9314610522575b600080fd5b34801561012e57600080fd5b506101376
                105b2565b005b34801561014557600080fd5b5061014e610678565b005b34801561015c57600080fd5b50610165
                6107b8565b604051808381526020018281526020019250505060405180910390f35b34801561018e57600080fd5
                b506101ad600480360381019080803590602001909291905050506107ca565b6040518082815260200191505060
                405180910390f35b3480156101cf57600080fd5b506101d86107e6565b604051808281526020019150506040518
                0910390f35b3480156101fa57600080fd5b506102036107ec565b60405180828152602001915050604051809103
                90f35b34801561022557600080fd5b5061022e6107f2565b005b34801561023c57600080fd5b506102456109ac5
                65b6040518082815260200191505060405180910390f35b34801561026757600080fd5b506102706109c7565b60
                4051808381526020018281526020019250505060405180910390f35b34801561029957600080fd5b506102a2610
                9d9565b005b3480156102b057600080fd5b506102cf60048036038101908080359060200190929190505050610a
                2b565b604051808381526020018281526020019250505060405180910390f35b3480156102f857600080fd5b506
                10301610a4f565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffff
                ffffffffffffffffffff16815260200191505060405180910390f35b34801561034f57600080fd5b50610358610
                a74565b005b34801561036657600080fd5b5061036f610a76565b005b34801561037d57600080fd5b5061038661
                0a78565b604051808215151515815260200191505060405180910390f35b3480156103ac57600080fd5b506103d
                56004803603810190808035906020019092919080359060200190929190505050610a8b565b6040518082151515
                15815260200191505060405180910390f35b3480156103fb57600080fd5b5061042460048036038101908080359
                06020019092919080359060200190929190505050610ab6565b6040518082815260200191505060405180910390
                f35b34801561044657600080fd5b5061046560048036038101908080359060200190929190505050610ad5565b6
                040518082815260200191505060405180910390f35b34801561048757600080fd5b50610490610aed565b604051
                8080602001828103825283818151815260200191508051906020019080838360005b838110156104d0578082015
                1818401526020810190506104b5565b50505050905090810190601f1680156104fd578082038051600183602003
                6101000a031916815260200191505b509250505060405180910390f35b34801561051757600080fd5b506105206
                10b8b565b005b34801561052e57600080fd5b50610537610be8565b604051808060200182810382528381815181
                5260200191508051906020019080838360005b8381101561057757808201518184015260208101905061055c565
                b50505050905090810190601f1680156105a45780820380516001836020036101000a031916815260200191505b
                509250505060405180910390f35b3373ffffffffffffffffffffffffffffffffffffffff1660008090549061010
                00a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffff
                ff16141515610676576040517f08c379a0000000000000000000000000000000000000000000000000000000008
                15260040180806020018281038252600d8152602001807f4974206e6f74206f776e657221000000000000000000
                0000000000000000000081525060200191505060405180910390fd5b565b3373fffffffffffffffffffffffffff
                fffffffffffff166000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffff
                ffffffffffffffffffffffffffffffffff1614151561073c576040517f08c379a00000000000000000000000000
                0000000000000000000000000000000815260040180806020018281038252600d8152602001807f4974206e6f74
                206f776e6572210000000000000000000000000000000000000081525060200191505060405180910390fd5b600
                06001541415156107b6576040517f08c379a0000000000000000000000000000000000000000000000000000000
                0081526004018080602001828103825260148152602001807f546865206e756d206973206e6f74207a65726f210
                0000000000000000000000081525060200191505060405180910390fd5b565b6009806000015490806001015490
                5082565b6000816001600082825401925050819055506001549050919050565b60025481565b60015481565b337
                3ffffffffffffffffffffffffffffffffffffffff166000809054906101000a900473ffffffffffffffffffffff
                ffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff161415156108b6576040517f08c37
                9a00000000000000000000000000000000000000000000000000000000081526004018080602001828103825260
                0d8152602001807f4974206e6f74206f776e6572210000000000000000000000000000000000000081525060200
                191505060405180910390fd5b6000600154141515610930576040517f08c379a000000000000000000000000000
                00000000000000000000000000000081526004018080602001828103825260148152602001807f546865206e756
                d206973206e6f74207a65726f2100000000000000000000000081525060200191505060405180910390fd5b6000
                6002541415156109aa576040517f08c379a00000000000000000000000000000000000000000000000000000000
                081526004018080602001828103825260118152602001807f54686520737472206973206e6f7420302100000000
                000000000000000000000081525060200191505060405180910390fd5b565b60006064600160008282540192505
                081905550600154905090565b60078060000154908060010154905082565b3373ffffffffffffffffffffffffff
                ffffffffffffff167f40c49945ba7d793e77baa3ead5e1b9af0cdbb91bf123e31ed75f038ed31ce47a600154604
                0518082815260200191505060405180910390a2565b600b60205280600052604060002060009150905080600001
                54908060010154905082565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1
                681565b565b565b600560009054906101000a900460ff1681565b600080600183859060020a9004169050600181
                14610aaa576000610aad565b60015b91505092915050565b6000818302600160008282540192505081905550600
                154905092915050565b60066020528060005260406000206000915090505481565b600380546001816001161561
                01000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600
                18160011615610100020316600290048015610b835780601f10610b585761010080835404028352916020019161
                0b83565b820191906000526020600020905b815481529060010190602001808311610b6657829003601f1682019
                15b505050505081565b3373ffffffffffffffffffffffffffffffffffffffff166000809054906101000a900473
                ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1614151
                5610be657600080fd5b565b60048054600181600116156101000203166002900480601f01602080910402602001
                6040519081016040528092919081815260200182805460018160011615610100020316600290048015610c7e578
                0601f10610c5357610100808354040283529160200191610c7e565b820191906000526020600020905b81548152
                9060010190602001808311610c6157829003601f168201915b5050505050815600a165627a7a7230582017b30dd
                08d7d56aa4c0dc95f4fa895b4017ae3993e58d1554e5f69bd57a4669a0029",
                "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
                "gas": "0x138800000",
                "gasPrice": "0x5",
                "hash": "0xab45b5f8b7fc89bcd01dc7b84e90f14286ceafe169245034e0cf456dffee3fe1",
                "nonce": "0x1",
                "r": "0x1c5349dcdc02225c4c51b88608e396014c0a8362150c6f62cf151fefafa7d4ea",
                "s": "0x6785a3adda26484f0a86113c7073364e6a6a12fa8e709c953bdd293b855e2e7e",
                "to": null,
                "transactionIndex": "0x0",
                "v": "0x0",
                "value": "0x0"
            }
        ],
        "transactionsRoot": "0x46307207d660424ae2919d7121b83352cfae8e29973aeddb44e935050632f1a6",
        "uncles": []
    }
}

```


* Parameter Description

```
author           : Block address
extraData        : extra information
gasLimit         : Block defined fuel limit
gasUsed          : The amount of fuel actually used by the block
hash             : hash
logsBloom        : Brown filter
miner            : Miner address
number           : Block height
parentHash       : Parent block hash
receiptsRoot     : Receipt hash
sha3Uncles       : Uncle block hash
sign             : Block signature
size             : block size
stateRoot        : State hash
timestamp        : Block timestamp
totalDifficulty  : Total difficulty of the block
transactions     : Block contains transactions
        > baseGas	: The fuel value actually consumed by this transaction
        > blockHash	: Block hash of the block in which this transaction is located
        > blockNum	: The block height of the block where this transaction is located
        > txData	: Transaction content
             > from 	: Customize the transaction type of the transaction originator (same from the outer layer)
             > to 		: The transaction recipient of the custom transaction type (same as the outer to)
             > number	: Number of transactions for custom transactions
             > type 	: Transaction Type
             > xxx_type	: Other types in custom transaction types
        > data		: If the transaction is a contract, the data field is the contract content. 
        > from		: Transaction promoter
        > gas		: This transaction is expected to give a given fuel value
        > gasPrice	: The actual fuel unit price of this transaction
        > hash		: The hash value of this transaction
        > nonce		: The number of transactions initiated by the transaction initiator, each time a transaction is initiated nonce+1
        > v 		: Transaction signature
        > r 		: Transaction signature
        > s 		: Transaction signature
        > to 		: Transaction recipient
        > value 	: The number of transactions, the number of custom transactions is 0
transactionsRoot : Block transaction total hash
uncles           : uncle block
```

### Query a transaction in a specified block
* request
```
{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a","0"],"id":17}

or

{"jsonrpc":"2.0","method":"brc_getTransactionByBlockNumberAndIndex","params":["947","0"],"id":17}

```

* Instruction example
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a","0"],"id":17}' http://10.0.0.41:18545

or

curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockNumberAndIndex","params":["947","0"],"id":17}' http://10.0.0.41:18545
```

* Parameter Description
```
method : Method name,such as：brc_getTransactionByBlockHashAndIndex  or   brc_getTransactionByBlockNumberAndIndex
params : Array structure, parameter list
         > Array subscript 0: block height or block hash,such as： 0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a or 947
         > Array subscript 1: Make the first few transactions in the block, starting from 0
```

* Return result 1 (This case is a transfer transaction, other transactions are based on actual return)
```json
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "baseGas": "0x5f94",
        "blockHash": "0xd0b053266ccf7c58c7abab01aa953eebe74da491ce926128395f048f37393a33",
        "blockNumber": "0x11",
        "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "gas": "0x138800",
        "gasPrice": "0xd",
        "hash": "0x64537b4a6f0071d2e1d79cb37d0f83bffd2afd86593e081ff74ab70af4d10dfe",
        "nonce": "0x0",
        "to": "0x00000000000000000000000000000000766f7465",
        "transactionIndex": "0x0",
        "txData": [
            {
                "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
                "to": "0x042610e447c94ff0824b7aa89fab123930edc804",
                "transcation_numbers": "0x989680",
                "transcation_type": "0x2",
                "type": "0x2"
            }
        ],
        "value": "0x0"
    }
}

```

* Return result 2 (In this case, the deployment contract, other transactions are based on actual return)

```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "baseGas": "0x3f50c",
        "blockHash": "0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",
        "blockNumber": "0x3b3",
        "data": "6080604052604080519081016040528060018152602001600181525060076000820151816000015560
                        208201518160010155505034801561003f57600080fd5b50336000806101000a81548173fffffffffffffffffff
                        fffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff160217905550610cb2
                        8061008f6000396000f30060806040526004361061011d576000357c01000000000000000000000000000000000
                        00000000000000000000000900463ffffffff1680631a0f807f1461012257806321367521146101395780632758
                        be03146101505780633a837603146101825780633b9eac4b146101c35780634e70b1dc146101ee5780635499dcd
                        414610219578063598aaf8c146102305780635e46e5901461025b57806362a709f61461028d57806365b9b43114
                        6102a45780638da5cb5b146102ec5780638fc9f64f14610343578063928607c21461035a57806393af578d14610
                        371578063995e9228146103a0578063b18ba7f9146103ef578063b8dda9c71461043a578063c15bae841461047b
                        578063d81e866e1461050b578063e71b8b9314610522575b600080fd5b34801561012e57600080fd5b506101376
                        105b2565b005b34801561014557600080fd5b5061014e610678565b005b34801561015c57600080fd5b50610165
                        6107b8565b604051808381526020018281526020019250505060405180910390f35b34801561018e57600080fd5
                        b506101ad600480360381019080803590602001909291905050506107ca565b6040518082815260200191505060
                        405180910390f35b3480156101cf57600080fd5b506101d86107e6565b604051808281526020019150506040518
                        0910390f35b3480156101fa57600080fd5b506102036107ec565b60405180828152602001915050604051809103
                        90f35b34801561022557600080fd5b5061022e6107f2565b005b34801561023c57600080fd5b506102456109ac5
                        65b6040518082815260200191505060405180910390f35b34801561026757600080fd5b506102706109c7565b60
                        4051808381526020018281526020019250505060405180910390f35b34801561029957600080fd5b506102a2610
                        9d9565b005b3480156102b057600080fd5b506102cf60048036038101908080359060200190929190505050610a
                        2b565b604051808381526020018281526020019250505060405180910390f35b3480156102f857600080fd5b506
                        10301610a4f565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffff
                        ffffffffffffffffffff16815260200191505060405180910390f35b34801561034f57600080fd5b50610358610
                        a74565b005b34801561036657600080fd5b5061036f610a76565b005b34801561037d57600080fd5b5061038661
                        0a78565b604051808215151515815260200191505060405180910390f35b3480156103ac57600080fd5b506103d
                        56004803603810190808035906020019092919080359060200190929190505050610a8b565b6040518082151515
                        15815260200191505060405180910390f35b3480156103fb57600080fd5b5061042460048036038101908080359
                        06020019092919080359060200190929190505050610ab6565b6040518082815260200191505060405180910390
                        f35b34801561044657600080fd5b5061046560048036038101908080359060200190929190505050610ad5565b6
                        040518082815260200191505060405180910390f35b34801561048757600080fd5b50610490610aed565b604051
                        8080602001828103825283818151815260200191508051906020019080838360005b838110156104d0578082015
                        1818401526020810190506104b5565b50505050905090810190601f1680156104fd578082038051600183602003
                        6101000a031916815260200191505b509250505060405180910390f35b34801561051757600080fd5b506105206
                        10b8b565b005b34801561052e57600080fd5b50610537610be8565b604051808060200182810382528381815181
                        5260200191508051906020019080838360005b8381101561057757808201518184015260208101905061055c565
                        b50505050905090810190601f1680156105a45780820380516001836020036101000a031916815260200191505b
                        509250505060405180910390f35b3373ffffffffffffffffffffffffffffffffffffffff1660008090549061010
                        00a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffff
                        ff16141515610676576040517f08c379a0000000000000000000000000000000000000000000000000000000008
                        15260040180806020018281038252600d8152602001807f4974206e6f74206f776e657221000000000000000000
                        0000000000000000000081525060200191505060405180910390fd5b565b3373fffffffffffffffffffffffffff
                        fffffffffffff166000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffff
                        ffffffffffffffffffffffffffffffffff1614151561073c576040517f08c379a00000000000000000000000000
                        0000000000000000000000000000000815260040180806020018281038252600d8152602001807f4974206e6f74
                        206f776e6572210000000000000000000000000000000000000081525060200191505060405180910390fd5b600
                        06001541415156107b6576040517f08c379a0000000000000000000000000000000000000000000000000000000
                        0081526004018080602001828103825260148152602001807f546865206e756d206973206e6f74207a65726f210
                        0000000000000000000000081525060200191505060405180910390fd5b565b6009806000015490806001015490
                        5082565b6000816001600082825401925050819055506001549050919050565b60025481565b60015481565b337
                        3ffffffffffffffffffffffffffffffffffffffff166000809054906101000a900473ffffffffffffffffffffff
                        ffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff161415156108b6576040517f08c37
                        9a00000000000000000000000000000000000000000000000000000000081526004018080602001828103825260
                        0d8152602001807f4974206e6f74206f776e6572210000000000000000000000000000000000000081525060200
                        191505060405180910390fd5b6000600154141515610930576040517f08c379a000000000000000000000000000
                        00000000000000000000000000000081526004018080602001828103825260148152602001807f546865206e756
                        d206973206e6f74207a65726f2100000000000000000000000081525060200191505060405180910390fd5b6000
                        6002541415156109aa576040517f08c379a00000000000000000000000000000000000000000000000000000000
                        081526004018080602001828103825260118152602001807f54686520737472206973206e6f7420302100000000
                        000000000000000000000081525060200191505060405180910390fd5b565b60006064600160008282540192505
                        081905550600154905090565b60078060000154908060010154905082565b3373ffffffffffffffffffffffffff
                        ffffffffffffff167f40c49945ba7d793e77baa3ead5e1b9af0cdbb91bf123e31ed75f038ed31ce47a600154604
                        0518082815260200191505060405180910390a2565b600b60205280600052604060002060009150905080600001
                        54908060010154905082565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1
                        681565b565b565b600560009054906101000a900460ff1681565b600080600183859060020a9004169050600181
                        14610aaa576000610aad565b60015b91505092915050565b6000818302600160008282540192505081905550600
                        154905092915050565b60066020528060005260406000206000915090505481565b600380546001816001161561
                        01000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600
                        18160011615610100020316600290048015610b835780601f10610b585761010080835404028352916020019161
                        0b83565b820191906000526020600020905b815481529060010190602001808311610b6657829003601f1682019
                        15b505050505081565b3373ffffffffffffffffffffffffffffffffffffffff166000809054906101000a900473
                        ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1614151
                        5610be657600080fd5b565b60048054600181600116156101000203166002900480601f01602080910402602001
                        6040519081016040528092919081815260200182805460018160011615610100020316600290048015610c7e578
                        0601f10610c5357610100808354040283529160200191610c7e565b820191906000526020600020905b81548152
                        9060010190602001808311610c6157829003601f168201915b5050505050815600a165627a7a7230582017b30dd
                        08d7d56aa4c0dc95f4fa895b4017ae3993e58d1554e5f69bd57a4669a0029",
        "from": "0x042610e447c94ff0824b7aa89fab123930edc805",
        "gas": "0x138800000",
        "gasPrice": "0x5",
        "hash": "0xab45b5f8b7fc89bcd01dc7b84e90f14286ceafe169245034e0cf456dffee3fe1",
        "nonce": "0x1",
        "to": null,
        "transactionIndex": "0x0",
        "value": "0x0"
    }
}
```
* Parameter Description
```
blockHash        : block hash
blockNumber      : block height
from             : Transaction promoter
hash             : Transaction hash
nonce            : Number of transactions
to               : Transaction recipient
transactionIndex : Transaction number in the block
txData: Transaction content
             > from : Customize the transaction type of the transaction originator (same from the outer layer)
             > to : The transaction recipient of the custom transaction type (same as the outer to)
             > number: Number of transactions for custom transactions
             > type : Transaction Type
             > xxx_type: Other types in custom transaction types
data: If the transaction is a contract, the data field is the contract content. 
```

### Get transaction credentials
* request
```
{
    "jsonrpc":"2.0",
    "method":"brc_getTransactionReceipt",
    "params":[
        "0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"
    ],
    "id":1
}
```

* example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"],"id":1}' http://10.0.0.41:18545
```
* parameter description
```
method : method name, such as brc_getTransactionReceipt
params : array structure, parameter list, default is 1 element
         > array index 0: transaction hash
```
* results
```json
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"blockHash": "0xf65ad7f07d991a93ffd3e7f6d45fab3c0f6022b55c7dd53b5c615477ccbc88eb",
		"blockNumber": 1159,
		"contractAddress": "0xbb211c682d917ebf0383e8a3c2e6b4de148a645f",
		"cumulativeGasUsed": "0x5208",
		"from": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"gasUsed": "0x5208",
		"logs": [],
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"stateRoot": "0xa34fc2b8e86f5ae37d66c3cc775fe9fe0891a8a557c4d92dc32f7f20f3e0e131",
                "status": "1",
		"to": "0xffff19f5ada6a28821ce0ed74c605c8c086ceb35",
		"transactionHash": "0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954",
		"transactionIndex": 0
	}
}
```
* parameter description
```
blockHash        : the hash in the block on the exchange
blockNumber      : the blockNumber in the exchange
contractAddress  : the contractAddress when the contract is deployed; Otherwise, it is a random value
from             : transaction sender address
logs             : an array of the log objects generated by the transaction
logsBloom        : bloom filter, lightweight client for fast extraction of related logs
stateRoot        : transaction status root
status           : Transaction status 1 indicates success and 0 indicates failure
to               : the transaction receiver address, which is null for the contract creation transaction
transactionHash  : transactionHash
transactionIndex : the index number of a transaction within a block
```

### Get the chain ID
* request
```
{"jsonrpc":"2.0","id":20,"method":"brc_chainId","params":[]}
```

* example
```
curl -d '{"jsonrpc":"2.0","id":20,"method":"brc_chainId","params":[]}' http://10.0.0.41:18545
```
* parameter description
```
method : method name, such as:brc_chainId
params : Array structure, empty by default
```

* results
```json
{
	"id": 20,
	"jsonrpc": "2.0",
	"result": "0x23"
}
```
* parameter description
```
result : Represented chain ID, hexadecimal

```

### Query all candidates and their corresponding votes
* request
```
{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","-1"]}
```
* example
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","-1"]}' http://10.0.0.41:18545
```

* parameter description
```
method : method name, such as:brc_getVoted
params : Array structure, parameter list 
         > Array subscript 0: account address
         > Array subscript 1: block height, -1 represents the latest
```

* results
```json
{
  "id": 9,
  "jsonrpc": "2.0",
  "result": {
    "total_voted_num": "0x2",
    "vote": [{
      "address": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
      "voted_num": "0x2"
    }]
  }
}
```
* parameter description
```
result          : json-object array, number of tickets corresponding to address
total_voted_num : total votes cast
vote            : voting array, which address voting information is displayed to
                  > address   : the address of the vote
                  > voted_num : number of votes cast
```










