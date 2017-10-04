To get current exchange rates.

### Request

```
GET -> /wallet/exchangerates
```

### Response

These are the expected responses

#### Error states

```
Response code 500

{
  success: false,
  message: "Something went wrong getting exchange rates",
  stack: null
}
```

#### Success states

```
Response code: 200
{
  success: true,
  rates: rates
}
```

an example of the response is:

```
{
	"success": true,
	"rates": {
		"ADC": {
			"is_fiat": 0,
			"rate_btc": "0.000000380000000000000000",
			"last_update": "1507114568",
			"tx_fee": "0.00010000",
			"status": "online",
			"name": "AudioCoin",
			"confirms": "10",
			"can_convert": 0,
			"capabilities": ["payments", "wallet", "transfers"],
			"accepted": 1
		},
		"BTC": {
			"is_fiat": 0,
			"rate_btc": "1.000000000000000000000000",
			"last_update": "1375473661",
			"tx_fee": "0.00020000",
			"status": "online",
			"name": "Bitcoin",
			"confirms": "2",
			"can_convert": 1,
			"capabilities": ["payments", "wallet", "transfers", "convert"],
			"accepted": 1
		},
		"ETH": {
			"is_fiat": 0,
			"rate_btc": "0.069257665000000000000000",
			"last_update": "1507114568",
			"tx_fee": "0.00120000",
			"status": "online",
			"name": "Ether",
			"confirms": "5",
			"can_convert": 1,
			"capabilities": ["payments", "wallet", "convert"],
			"accepted": 1
		},
		"GBP": {
			"is_fiat": 1,
			"rate_btc": "0.000310175564395640000000",
			"last_update": "1507114568",
			"tx_fee": "0.00000000",
			"status": "online",
			"name": "British Pound",
			"confirms": "1",
			"can_convert": 0,
			"capabilities": [],
			"accepted": 0
		},
		"EUR": {
			"is_fiat": 1,
			"rate_btc": "0.000276766945111430000000",
			"last_update": "1507114568",
			"tx_fee": "0.00000000",
			"status": "online",
			"name": "Euro",
			"confirms": "1",
			"can_convert": 0,
			"capabilities": [],
			"accepted": 0
		},
		"USD": {
			"is_fiat": 1,
			"rate_btc": "0.000236333574411110000000",
			"last_update": "1507114568",
			"tx_fee": "0.00000000",
			"status": "online",
			"name": "United States Dollar",
			"confirms": "1",
			"can_convert": 0,
			"capabilities": [],
			"accepted": 0
		}
	}
}
```