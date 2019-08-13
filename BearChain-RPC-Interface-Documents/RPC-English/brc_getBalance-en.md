### brc_getBalance : Get account information
* request：
```
{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params：["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}
```

* example
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://10.0.0.41:18545
```

* submit parameters
```
method : method name, such as brc_getBalance
params : array structure, parameter list
         > array index 0 : account address, such as: 0 xffe917db507e44e0a050227708f6af7ecf21790c
         > array index 1 : Block situation (passable value: latest, earliest, pending), default passes: latest,represents the latest block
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
```
* parameter description
```
Address     		: Account address, such as: 0 x042610e447c94ff0824b7aa89fab123930edc805
BRC         		: Number of linked COINS owned by the account address
FBRC        		: Number of blockchain COINS whose account address is frozen
FBalance    		: The number of fuel COINS whose account address has been frozen
balance     		: The number of fuel coinsowned by the account address
ballot      		: Number of votes in a ballot from an account address
cookieinsummury		: Block profit
poll        		: If the address is a campaign address, it is the number of votes cast for that account by another account
nonce       		: The number of times the transaction sender is recorded
vote        		: Voteing situation
			> For null to say no vote
			> Where data is available, which addresses are recorded for voting
				> Address	: record the address of the voted person
				> vote_num  : Number of votes recorded for the voter
```

