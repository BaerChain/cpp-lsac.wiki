### brc_chainId : Get the chain ID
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