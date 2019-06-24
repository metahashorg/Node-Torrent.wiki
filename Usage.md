# API List

* [status](https://github.com/metahashorg/Node-Torrent/wiki/Usage#status)
* [get-count-blocks](https://github.com/metahashorg/Node-Torrent/wiki/Usage#get-count-blocks)
* [fetch-balance](https://github.com/metahashorg/Node-Torrent/wiki/Usage#fetch-balance)

# API Reference

## status
Method returns the current state of the torrent node. 
### Parameters
none
### Returns
`result` - ok/error

`version` - torrent_node version

`git_hash` - torrent_node git_hash
### Example
```shell
// Request
curl -X POST --data '{"id":1,"method":"status"}' 52.221.238.117:5795/status

// Result
{
	"result": "ok",
	"version": "0.92",
	"git_hash": "0c2e3659f2057148e4ac65f35cce655dcb6ef420"
}
```

## get-count-blocks
Method returns the number of blocks in the blockchain.
### Parameters
none
### Returns
`count_blocks` - count blocks
### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"get-count-blocks"}' 172.104.157.248:5795

// Result
{
	"id": 1,
	"result": {
		"count_blocks": 929351
	}
}
```

## fetch-balance
**Supported on version 0.110**  
It returns current balance for the specified in the request address in the network where MHC client runs.
### Parameters
`address` - wallet address in HEX format
### Returns
`address` - wallet address in HEX format

`received` - amount received

`spent` - amount spent

`delegate` - amount delegated from this address

`undelegate ` - amount undelegated from this address (returned to this address)

#### Calculated fields
`currentDelegate` - `delegate` minus `undelegate` (in this example 159150000000 - 158150000000 = 1000000000, in macro units 1000 MHC)

### Example
```BASH
// Request
curl -X POST --data '{"id":1,"params":{"address": "0x00198d5800883f696e6ddbcd2a299b47e65f2ae468eaee8717"}}' 0.0.0.0:5795/fetch-balance
```

```JSON
// Result
{
	"id": 1,
	"result": {
		"address": "0x00198d5800883f696e6ddbcd2a299b47e65f2ae468eaee8717",
		"received": 2532089229273,
		"spent": 2519135727137,
		"count_received": 3872,
		"count_spent": 190,
		"count_txs": 4052,
		"block_number": 872075,
		"currentBlock": 872090,
		"hash": "416981862921602939",
		"countDelegatedOps": 3589,
		"delegate": 159150000000,
		"undelegate": 158150000000,
		"delegated": 48314170016191,
		"undelegated": 38315345668988,
		"reserved": 0,
		"countForgedOps": 140,
		"forged": 2029524028861
	}
}
```