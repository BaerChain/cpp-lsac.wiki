## Gets contract function execution information
```
function: gets the return value of the contract function
```
### Required parameter
```
from: the caller address
to: contract address
gas: [optional] gas integer for transaction execution
gasPrice: [optional] the gasPrice integer used for each gas payment
value: [optional] an integer of the value sent with this transaction
data: hash of method signature and encoding parameters (that is, the value of 'input')
BLOCK PARAMETER:integer BLOCK number, or string "latest", "decision" or "pending"
```
### Sample request:
```
 curl -X POST --data '{"jsonrpc":"2.0","method":"brc_call","params":[{"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec","to":"0x6b1845bd326c105e6109bdbfddd3c0d8e42b3aa0","data":"0xa546addb0000000000000000000000000000000000000000000000000000000000000001"}, "latest"],"id":1}' http://127.0.0.1:8081
```
### JSON example returned (result: the result returned by the contract function):
```
{"id":1,"jsonrpc":"2.0","result":"0x0000000000000000000000000000000000000000000000000000000000003039"}
```
