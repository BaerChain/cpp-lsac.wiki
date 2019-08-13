## BaerChain coupling system RPC interface
### brc_getPendingOrderPoolForAddr : Gets the matching transaction at the specified address
* request:
```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec", "10", "latest"],"id":1}
```
* Example
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec", "10", "latest"],"id":1}' http://10.0.0.41:18545
```
* Parameter description
```
method : [required], the method name, such as: brc_getPendingOrderPoolForAddr
params : [required], parameter list, array structure
         > array index 0 : Originator address, such as: 0 xffe917db507e44e0a050227708f6af7ecf21790c
         > array index 1 : data size, default is 10
         > array index 2 : block height (passable value: latest, earliest, pending), default passes: latest,represents the latest block
```
* results
```json
{
	"id":1,
	"jsonrpc":"2.0",
	"result":[{
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x6f4d0684e25cb76930ae5965b627e56b0c4a030231b83a7f6b1b8e21e48e5819",
		"create_time":"0x16afe6f1d40",
		"order_token_type":"FUEL",
		"order_type":"sell",
		"price":"100000000",
		"source_amount":"10000000000",
		"token_amount":"10000000000"},
           {
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x6f4d0684e25cb76930ae5965b627e56b0c4a030231b83a7f6b1b8e21e48e5819",
		"create_time":"0x16afe6f1d40",
		"order_token_type":"FUEL",
		"order_type":"sell",
		"price":"100000000",
		"source_amount":"10000000000",
		"token_amount":"10000000000"
}]
}
```
* parameter description
```
result           : json-object array, transaction array
Address          : Address are cancelled, such as: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec
Hash             : waiting for broker trading Hash
create_time      : the timestamp from which the transaction was initiated
order_token_type : the currency type, FUEL(Cookie)
order_type       : "buy" means buy, "sell" means sell
price            : the unit price(8-bit precision, such as: unit price is 1, then enter 100000000)
source_amount    : total number of hangs(8-bit precision, such as: sell 1 cookie, it is 100000000)
token_amount     : the number of outstanding transactions(8-bit precision, such as: the number of unfilled is 0.8, it is 80000000)
```