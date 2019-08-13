### brc_getVoted : Query all candidates and their corresponding votes
* request
```
{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}
```
* example
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://10.0.0.41:18545
```

* parameter description
```
method : method name, such as:brc_getVoted
params : Array structure, parameter list 
         > Array subscript 0: account address
         > Array subscript 1: Block situation (passable value: latest, earliest, pending), default passes: latest,represents the latest block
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

