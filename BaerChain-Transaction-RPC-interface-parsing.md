## Submit a transfer transaction
#### request：
```
{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}
```
### Note: You must unlock the transfer account before all transactions.

#### Example
```
curl -d '{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}' http://10.0.0.41:18545
```
####  Parameter specification
```
"method" : [required] method name, such as : brc_sendRawTransaction
"params" : [required] parameter list, such as:①
```
* ①Raw value of signature transaction,string type, as follows:
```
"0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"
```
#### Returns example
```json
{
    "id": 12,
	"jsonrpc": "2.0",
	"result": "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3"
}
```
#### Returns a parameter description
```
"result" : "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3" transaction hash
```

## Json description of the transaction being signed
### About vote
#### Request Json file (vote_data.json)
```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0x1388",
		"data":[
			{
				"type":1,
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"m_to":"0x4eb60bfab454b5aaece4e8759e62ed36266fde39",
				"m_vote_type":5,
				"m_vote_numbers":1
			}
		],
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```

### Parameter specification
```
from     : poll account address (changed with m_vote_type)
to       : fixed address that cannot be changed
data     : poll transaction data, array structure
           > type           : fixed to 1 for voting
           > m_from         : voting account address
           > m_to           : the address of the account being voted on
           > m_vote_type    : (1) type of voting transaction: 
                                  (1: buy tickets  2: sell tickets  3: apply to be a candidate  4: revoke to be a candidate  5: vote  6: cancel to vote)
                              (2) this example is of type 5. If 1, 2, 3, 4, and 6 are selected, the address m_from and m_to are the same address
                              (3) note : you need to buy tickets before voting => (1: buy tickets);
                                         the voting address needs to be a candidate before it can be voted on => (3: apply to be a candidate)
           > m_vote_numbers : The number of votes
value    : defaults to 0
nonce    : nonce value, +1 after each execution
gas      : gas integer for transaction execution
gasPrice : the gasPrice integer used for each gas payment
keys     : the private key of the from address
```
### 3 json files about transfer transactions
#### 1. request Json file (transfer1_data.json)
```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":2,
				"m_from":"",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x1"
			}
		],
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```

#### Parameter specification
```
from     : transfer out account address
to       : fixed address that cannot be changed
value    : defaults to 0
data     : transfer transaction data, array structure
           > type                  : fixed at 2, indicating transfer transaction
           > m_from                : null by default
           > m_to                  : the address to which the transfer is made
           > m_transcation_type    : the default value is 1, representing transfer
           > m_transcation_numbers : the amount of transfer, the default is hexadecimal system
nonce    : nonce value, +1 after each execution
gas      : gas integer for transaction execution
gasPrice : the gasPrice integer used for each gas payment
keys     : the private key of the from address
```

#### 2. request the Json file (transfer2_data.json)
```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"042610e447c94ff0824b7aa89fab123930edc805",
		"value":"0x8",
		"data":[],
		"nonce":"0x1",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```
#### Parameter specification
```
from     : transfer out account address
to       : the address where the transfer is accepted
value    : transfer amount, in hexadecimal
data     : transfer transaction data, this method is empty
nonce    : nonce value, +1 after each execution
gas      : gas integer for transaction execution
gasPrice : the gasPrice integer used for each gas payment
keys     : the private key of the from address
```

#### 3. batch transaction, request Json file (transfer3_data.json)
```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":2,
				"m_from":"",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x1"
			},
			{
				"type":2,
				"m_from":"",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x1"
			}
		],
		"nonce":"0x2",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```
#### Parameter specification
```
Parameter description of the same mode 1, except that data can contain multiple transaction data
```
### About the exchange
#### Pending transaction, request Json file (pending_data.json)
```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":3,
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"m_type":1,
				"m_token_type":1,
				"m_buy_type":1,
				"m_num":"0x1",
				"m_price":"0x2"
			}
		],
		"nonce":"0x00",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```

#### Parameter specification 
```
from     : the address of pending order transaction 
to       : fixed address that cannot be changed
data     : Detailed data of pending orders
           > type         : fixed at 3, indicating pending order transaction
           > m_from       : the address of pending order transaction
           > m_type       : buy and sell type (1: sell, 2: buy)
                            note : when m_type is 1, m_price must be 0
           > m_token_type : currency type (0: BRC, 1: cookie)
           > m_buy_type   : price type (0: market price, 1: limited price)
                            note : (1)when m_buy_type is 1,m_num and m_price cannot be 0
                                   (2)when m_buy_type is 0,m_num is not 0,m_pirce is 0
                                   (3)When placing orders at the market price(that is, when m_buy_type is 0), 
                                      there should be corresponding orders in the trading pool that can be stamped and succeed.
                                      Otherwise, the check cannot be passed and the order cannot be placed
           > m_num        : the number of items to buy or sell (BRC or cookie)
           > m_price      : when m_buy_type is 1, the unit price for each BRC or cookie purchased or sold
                            when m_buy_type is 0, is the total price of the buy and sell BRC or cookie
value    : defaults to 0
nonce    : nonce value, +1 after each execution
gas      : gas integer for transaction execution
gasPrice : the gasPrice integer used for each gas payment
keys     : private key of pending single address
```

#### Cancel the order, Request the Json file (cancel_data.json)
```json
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":4,
		                "m_hash":"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"
			}
		],
		"nonce":"0x00",
		"gas":"0x13880",
		"gasPrice":"0x1388"
	}
	],
	"keys":[
		"8RioSGhgNUKFZopC2rR3HRDD78Sc48gci4pkVhsduZve"
	]
}
```
#### Parameter specification

```
from     : Address for cancellation of pending order transaction
to       : fixed address that cannot be changed
data     : order cancellation data
           > type   : the type is fixed to 4, indicating the cancellation transaction
           > m_hash : the hash value of the cancellation order, which is used to find the pending order and then cancellation the pending order
value    : defaults to 0
nonce    : nonce value, +1 after each execution
gas      : gas integer for transaction execution
gasPrice : the gasPrice integer used for each gas payment
keys     : cancels the private key of the pending order address
```
## Voting transaction, transfer transaction, pending transaction and cancellation transaction execution instruction and query
### voting transaction
#### Example

> is implemented according to the actual situation: 

> (1) buy tickets; (2) sell tickets; (3) apply to become a candidate; (4) cancel the candidacy; (5) vote; (6) cancel the vote.

* instruction example:
```
./cmdWallet -j ./vote_data.json -s 10.0.6.122:33050
```

#### If execution 1: buy 10 tickets
* query instruction
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["6e8c3d142894db1e06a026497f6b506c49069908","-1"]}' 10.0.6.122:33050
```
* query results
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0x6e8c3d142894db1e06a026497f6b506c49069908","BRC":"0x1dfc3c700884a60c3ffffce","BlockReward":[{"blockNum":"0x8","rewardNum":"0x73b3240"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0x17fcfd266d36eb35c4cdc0","ballot":"0xa","nonce":"0x1","poll":"0x0","vote":null}}
```
> "ballot":"0xa" means a ballot of 10. If there is no ticket buying operation, it is 0
#### If execution 2: sell 1 ticket
* query results
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0x6e8c3d142894db1e06a026497f6b506c49069908","BRC":"0x1dfc3c700884a60c3ffffd3","BlockReward":[{"blockNum":"0x48","rewardNum":"0x73b3240"},{"blockNum":"0x8","rewardNum":"0x73b3240"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0x17fcfd266d36eb2e899b80","ballot":"0x9","nonce":"0x2","poll":"0x0","vote":null}}
```
> "ballot":"0x9" signifies that a ballot is 9 and one ballot is sold

#### If execution 3: apply to be a candidate (application address is: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec)
* query instruction
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getElector","params":["-1"]}' 10.0.6.122:33050
```
* query results
```
{"id":9,"jsonrpc":"2.0","result":{"electors":[{"address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","vote_num":"0x0"}]}}
```
> Electors for array structure, shown as the address of the candidate, 

> this example 0 xe523e7c59a0725afd08bc9751c89eed6f8e16dec the nominee application is successful, are shown here, 

> if you have other address the nominee application is successful, will be displayed again one by one

#### If execute 5: vote 5 votes
* query instruction
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["6e8c3d142894db1e06a026497f6b506c49069908","-1"]}' 10.0.6.122:33050
```
* query results
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0x6e8c3d142894db1e06a026497f6b506c49069908","BRC":"0x1dfc3c700884a60c3ffffd3","BlockReward":[{"blockNum":"0x5e","rewardNum":"0x73b3240"},{"blockNum":"0x48","rewardNum":"0x73b3240"},{"blockNum":"0x8","rewardNum":"0x73b3240"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0x17fcfd266d36eb274e6940","ballot":"0x4","nonce":"0x3","poll":"0x0","vote":[{"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","vote_num":"0x5"}]}}
```
> address: "Address":"0x6e8c3d142894db1e06a026497f6b506c49069908"  and votes for the 

> address: "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec" by 5 votes:"vote_num":"0x5"

* query 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec votes
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.6.122:33050
```

* query results
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","BRC":"0x1dfc3c700884a60c4000000","BlockReward":[{"blockNum":"0x1a4","rewardNum":"0x73b3240"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0x17fcfd266d36eb35c4cdc0","ballot":"0x0","nonce":"0x1","poll":"0x5","vote":null}}
```
> you can see the address 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec has received five votes to vote: "poll" : "0x5"

#### If execute 6: cancel the vote by 1 vote
* query instruction
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.6.122:33050
```

* query results
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","BRC":"0x1dfc3c700884a60c4000000","BlockReward":[{"blockNum":"0x237","rewardNum":"0x73b3240"},{"blockNum":"0x1a4","rewardNum":"0x73b3240"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0x17fcfd266d36eb35c4cdc0","ballot":"0x0","nonce":"0x1","poll":"0x4","vote":null}}
```
> the address: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec votes to 4:"poll":"0x4",indicates that the voter has revoked 1 ballot
#### if executed 4: cancel the candidacy (0xe523e7c59a0725afd08bc9751c89eed6f8e16dec)
* query instructions
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getElector","params":["-1"]}' 10.0.6.122:33050
```
> available there is no address: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec electors

### Transfer transaction
#### Example of transfe(the three methods have the same instruction)
* query before transfer
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["e523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.0.41:36100
```
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["042610e447c94ff0824b7aa89fab123930edc805","-1"]}' 10.0.0.41:36100
```
* query results
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","BRC":"0x1f711def073e900000","FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0xa4d88ddd94000","ballot":"0x0","nonce":"0x0","poll":"0x0","vote":null}}
```
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0x042610e447c94ff0824b7aa89fab123930edc805","BRC":"0x1f711def073e900000","FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0xa4d88ddd94000","ballot":"0x0","nonce":"0x0","poll":"0x0","vote":null}}
```
> address: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec BRC number for "the BRC" : "0x1f711def073e900000"

> address: 0x042610e447c94ff0824b7aa89fab123930edc805 BRC number for "the BRC" : "0x1f711def073e900000"

#### Test transfer 1BRC
* sample execution instructions (same as the three method instructions)
```
../cmdWallet -j ./1_transfer_data.json -s 10.0.0.41:36100
```
* query results
```
{"id":1,"jsonrpc":"2.0","result":"0x3d55b1004e779b7533aaa6c06835538ff1ad9b0701f5531a322f9903acea1b08"}
```
> means the transfer was successful

#### Query the transfer result
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","BRC":"0x1f711def073e8fffff","BlockReward":[{"blockNum":"0x134","rewardNum":"0x6d98a40"},{"blockNum":"0x114","rewardNum":"0x6d98a40"}],"FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0xa4d88d6ffb5c0","ballot":"0x0","nonce":"0x1","poll":"0x0","vote":null}}
```
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0x042610e447c94ff0824b7aa89fab123930edc805","BRC":"0x1f711def073e900001","FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0xa4d88ddd94000","ballot":"0x0","nonce":"0x0","poll":"0x0","vote":null}}
```
> Address: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec BRC number for "BRC" : "0x1f711def073e8fffff", reduce 1 BRC,

> Address: 0x042610e447c94ff0824b7aa89fab123930edc805 BRC number for "BRC" : "0x1f711def073e900001", increase 1 BRC,

> indicates successful transfer


### Instructions on the exchange

* please refer to the relevant instructions and instructions

[BaerChain coupling system RPC interface](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-coupling-system-RPC-interface)