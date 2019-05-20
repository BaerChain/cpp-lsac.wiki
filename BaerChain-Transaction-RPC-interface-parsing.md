## Submit a transfer transaction
request：
```
{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}
```
### Note: You must unlock the transfer account before all transactions.

## Example
```
curl -d '{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}' http://10.0.0.41:18545
```

## Submit parameters
| parameter name |  Required or not | Types of  | Example  | Description  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|  method |  yes | string  | "brc_sendRawTransaction"  | Method name  |
|  params | yes  |  array |  See the example below |  parameter list |

## Params parameter description
|parameter name|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|0|yes|string|“0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060”|签名交易的raw值|

## Return parameter
|  parameter name |  Required or not | Types of  | Example  | Description  |
|------------|------------|------------|------------|------------|
|result|yes|string|"0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3"|Trading hash|


## Return example
```json
{
    "id": 12,
	"jsonrpc": "2.0",
	"result": "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3"
}
```

## Signed transaction json description
### About voting
#### request
```json
{
	"from": "e523e7c59a0725afd08bc9751c89eed6f8e16dec",
	"to": "0x00000000000000000000000000000000766f7465",
	"value": "0x1388",
	"data": [{
		"m_type": 1,
		"m_from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"m_to": "0x4eb60bfab454b5aaece4e8759e62ed36266fde39",
		"m_vote_type": 1,
		"m_vote_numbers": "0x1a3d88"
	}],
	"nonce": "0x1388",
	"gas": "0x1388",
	"gasPrice": "0x1388"
}
```
#### Params parameter description
|parameter name|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|from|yes|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|Transfer account|
|to|yes|string|"0x00000000000000000000000000000000766f7465"|Call must fill this address|
|data|yes|string|See the example below|Voting transaction data|
|value|yes|string|"0x1"|Number of operations|
|nonce|yes|string|"0x0"|Nonce value|
|gas|yes|string|"21000"|Estimated gas|
|gasPrice|yes|string|"0x4a817c800"|Gas unit price|

#### Data parameter description
|parameter name|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|m_type|yes|int|1|Operational behavior: 1 vote; 2 brc transfer; 3 pending order; 4 withdrawal order|
|m_from|yes|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|Voting account|
|m_to|yes|string|"0xffff19f5ada6a28821ce0ed74c605c8c086ceb35"|Transfer to account|
|m_vote_type|yes|int|1|Voting type (1: Buying a ticket 2: Selling a ticket 3: Applying to be a candidate 4: Revoking to be a candidate 5: Voting 6: Cancel a vote)|
|m_vote_numbers|yes|string|"0x1a3d88"|Number of votes|


### About transfer
```
{
	"source":[
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0x1388",
		"data":[
			{
				"type":2,
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":1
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

#### Params parameter description
|parameter name|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|from|yes|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|Transfer account|
|to|yes|string|"0x00000000000000000000000000000000766f7465"|Call must fill this address|
|data|yes|string|See the example below|Voting transaction data|
|value|yes|string|"0x1"|Number of operations|
|nonce|yes|string|"0x0"|Nonce value|
|gas|yes|string|"21000"|Estimated gas|
|gasPrice|yes|string|"0x4a817c800"|Gas unit price|

#### Data parameter description
|parameter name|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|m_type|yes|int|1|Operational behavior: 1 vote; 2 brc transfer; 3 pending order; 4 withdrawal order|
|m_from|yes|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|Transfer account|
|m_to|yes|string|"0xffff19f5ada6a28821ce0ed74c605c8c086ceb35"|Transfer to account|
|m_transcation_type|yes|int|1|Transfer transaction type (1: transfer)|
|m_transcation_numbers|yes|string|"0x1a3d88"|Transfer amount|

### About the exchange
```json
{
	"from": "0x4eb60bfab454b5aaece4e8759e62ed36266fde39",
	"to": "0x00000000000000000000000000000000766f7465",
	"value": "0x1",
	"data": [{
		"type": 1,
		"m_from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"m_type":1,
		"m_token_type":0,
		"m_buy_type":1,
		"m_num":"0xacd3b0",
		"m_price":"0xa87783db",
		"m_hash":"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"
	}],
	"nonce": "0x0",
	"gas": "21000",
	"gasPrice": "0x4a817c800"
}
```
#### Params parameter description

|parameter name|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|from|yes|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|Transfer account|
|to|yes|string|"0x00000000000000000000000000000000766f7465"|Call must fill this address|
|data|yes|json-object array|See the example below|Voting transaction data|
|value|yes|string|"0x1"|Number of operations|
|nonce|yes|string|"0x0"|Nonce value|
|gas|yes|string|"21000"|Estimated gas|
|gasPrice|yes|string|"0x4a817c800"|Gas unit price|


|parameter name|Required or not|Types of|Example|Description|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|type|yes|int|1|Operational behavior: 1 vote; 2 brc transfer; 3 pending order; 4 withdrawal order|
|m_from|yes|string|"0xffe917db507e44e0a050227708f6af7ecf21790c"|Operating account|
|m_type|yes|int|1|Perform operation: 1 sell; 2 buy |
|m_token_type|yes|int|1|Operating object： brc； 1 cookie |
|m_buy_type|yes|int|1|Operation type: 0 Market price 1 Limit price Note: When it is 1, m_num and m_price cannot be 0; when it is 0, m_num is 0, m_pirce is not 0|
|m_num|yes|string|"0xacd3b0"|number|
|m_price|yes|string|"0xa87783db"|price|
|m_hash|yes|string|"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"|Trading hash. Note: Only the field and type field are available for withdrawal.|