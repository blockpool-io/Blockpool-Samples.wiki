To get current exchange rates.

### Request

```
GET -> /wallet/external/exchangerates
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
			"name": "AudioCoin"
		},
		"BTC": {
			"is_fiat": 0,
			"rate_btc": "1.000000000000000000000000",
			"last_update": "1375473661",
			"name": "Bitcoin"
		},
		"ETH": {
			"is_fiat": 0,
			"rate_btc": "0.069257665000000000000000",
			"last_update": "1507114568",
			"name": "Ether"
		},
		"GBP": {
			"is_fiat": 1,
			"rate_btc": "0.000310175564395640000000",
			"last_update": "1507114568",
			"name": "British Pound"
		},
		"EUR": {
			"is_fiat": 1,
			"rate_btc": "0.000276766945111430000000",
			"last_update": "1507114568",
			"name": "Euro"
		},
		"USD": {
			"is_fiat": 1,
			"rate_btc": "0.000236333574411110000000",
			"last_update": "1507114568",
			"name": "United States Dollar"
		}
	}
}
```