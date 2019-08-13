### brc_blockNumber : Get block height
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