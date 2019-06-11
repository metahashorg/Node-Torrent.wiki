**DRAFT**

# fetch-balance

## Parameters

## Returns

```
// Request
curl -X POST --data '{"id":1,"params":{"address":
"0x0034e78a1f332ca6004dced29bceb308d7d0247f6be3bce1d3"}}'
0.0.0.0:7597/fetch-balance

// Result
{
	"result": {
		"address": "0x0034e78a1f332ca6004dced29bceb308d7d0247f6be3bce1d3",
		"received": 4000000094,
		"spent": 94,
		"count_received": 3,
		"count_spent": 2,
		"count_txs": 5,
		"block_number": 425,
		"currentBlock": 425,
		"countDelegatedOps": 2,
		"delegate": 300,
		"undelegate": 300,
		"delegated": 0,
		"undelegated ": 0,
		"reserved": 0,
		"countForgedOps": 1,
		"forged": 100,
		"hash": "15390397016359630504"
	}
}
```