### Get all current addresses for an account [SECURED](BiT_Generic_Authentication)

_uses the authentication information provided for the bit user control authentication_

#### Request

```
GET -> /wallet/adc/addresses
GET -> /wallet/bpl/addresses
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
  success: false,
  message: "error reading wallet from database",
  stack: { an error stack }
}
```
```
Response code 404
{
  success: false,
  message: "this account does not exist",
  stack: null
}
```

##### Success

```
{
  "account": "uniqueNameForThisAccount",
  "addresses": ["the address created for the wallet", "maybe another address as well"]
}
```