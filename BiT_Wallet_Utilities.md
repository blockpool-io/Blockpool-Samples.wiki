Below are unsecured utilities available to all via BiT.

### Get current BPL Supply

#### Request

```
GET -> /wallet/utilities/bpl/supply
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
  success: false,
  message: "Something went wrong",
  stack: { an error stack }
}
```

##### Success

```
{
  "success": true,
  "supply": 'the current supply of BPL'
}
```

### Exchange Rates

#### Request

```
GET -> /wallet/utilities/exchangerates
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
  success: false,
  message: "Something went wrong getting exchange rates",
  stack: { an error stack }
}
```

##### Success

```
{
  "success": true,
  "rates": [ an array of exchange rates for all BiT supported currencies ]
}
```