### brc_getBlockByHash : Blocking blocks by block hashing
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

* result
```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"author": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"extraData": "0xd68094302e392e302b2b32313163524c696e7578474e55",
		"gasLimit": "0x100000000",
		"gasUsed": "0x5f98",
		"hash": "0xc13c96ac7f6456cfc51a893db809b968b842be0a7f5cb1a6f099ec1a05c3afb1",
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"miner": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"number": "0xa",
		"parentHash": "0x02e17ab283e1533df680a748938b38a79f955f58682130ebdc02ed8f00a66c22",
		"receiptsRoot": "0x22c688cf462219b87d78ea5efeb8f7fe39a426b3ca35bfcfe489f3fa5f23f1d4",
		"sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
		"sign": "0xe535b3abd8ae1574ef4870587ca3cb6c29701659cdef214f5c51b385d55861ae7d45c8534485e6d49d93a8f0f857cd259a4f725b1eceb51de23f16b71201f25f00",
		"size": "0x48",
		"stateRoot": "0x4f9dd28259090b3946f9c94a39e6e1f04e46433b3b80943b5f752304d598b7b4",
		"timestamp": "0x16c811ee3c8",
		"totalDifficulty": "0xdc",
		"transactions": [{
			"baseGas": "0x5f98",
			"blockHash": "0xc13c96ac7f6456cfc51a893db809b968b842be0a7f5cb1a6f099ec1a05c3afb1",
			"blockNumber": "0xa",
			"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
			"gas": "0x138080",
			"gasPrice": "0x5",
			"hash": "0xfad645eb5c77dc8bed9ef51b88f8130b80b25c3884ab4f8b0f3afbb4770943cd",
			"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
			"nonce": "0x1",
			"r": "0xf11dcb619d626f5cc427a58a28835a88fb03505d33420e0c8e412fc30cba4890",
			"s": "0x503afee857237caf2cb7cd0da80c56a61725e5d6930ed91173f380c9062f8648",
			"to": "0x00000000000000000000000000000000766f7465",
			"transactionIndex": "0x0",
			"v": "0x1",
			"value": "0x0"
		}],
		"transactionsRoot": "0x3263f9005b856915f42427ded1ede61eca74eff8ffa7248c94553d91bce77c7b",
		"uncles": []
	}
}

```

* Parameter Description

```
author           : Block address
extraData        : Extra information
gasLimit         : Block defined fuel limit
gasUsed          : The amount of fuel actually used by the block
hash             : Hash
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
        > baseGas	: The fuel value actually consumed by this transaction
        > blockHash	: Block hash of the block in which this transaction is located
        > blockNum	: The block height of the block where this transaction is located
        > from		: Transaction promoter
        > gas		: This transaction is expected to give a given fuel value
        > gasPrice	: The actual fuel unit price of this transaction
        > hash		: The hash value of this transaction
	> input		: Serialized data for transactions or contracts
        > nonce		: The number of transactions initiated by the transaction initiator, each time a transaction is initiated nonce+1
        > v 		: Transaction signature
        > r 		: Transaction signature
        > s 		: Transaction signature
        > to 		: Fixed address
        > value 	: Numerical value
transactionsRoot : Block transaction total hash
uncles           : Uncle block
```