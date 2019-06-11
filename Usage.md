**DRAFT**

# fetch-balance
**Supported on version 0.110**  
It returns current balance for the specified in the request address in the network where MHC client runs.


## Parameters
1. `address` - wallet address in HEX format

## Returns
1. `address` - wallet address in HEX format
2. `received` - amount received
3. `spent` - amount spent
4. `delegate` - amount delegated from this address
5. `undelegate ` - amount undelegated from this address (returned to this address)

### calculated fields

1. `currientDelegate` - `delegate` minus `undelegate` (in this example 159150000000 - 158150000000 = 1000000000, in macro units 1000 MHC)

## Example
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