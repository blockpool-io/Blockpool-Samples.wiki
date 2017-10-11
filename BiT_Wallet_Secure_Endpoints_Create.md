### Create a new wallet for an account [SECURED](BiT_Generic_Authentication)

#### Request

This will create a new wallet for the authenticated user. If a wallet has already been created for the user it will just return the existing wallet information

```
POST -> /wallet/adc?polling=false
POST -> /wallet/bpl?polling=false
{ }

OR

{
  "seedAccount": {
    "sourceAccount": "the master wallet BiT Account Name",
    "amount": 10
  }
}
```

- query string parameter _polling_ when set to 'false' will carry out all sending of funds within the same request rather than redirecting as described below.

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
  success: false,
  message: "error getting wallet from database for account { bitid }",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "error creating wallet for new account { bitid }",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "error creating new wallet in database for { bitid }",
  stack: { an error stack }
}
```

**in addition to these error responses please see [sendFunds](#sendfunds) if you have used _seedAccount_**

##### Success

If the wallet is new:
```
Response code 201
{
  "succcess": true,
  "addresses": [ "the address created for the wallet" ]
}
```

If the wallet is pre-existing:
```
Response code 200
{
  "succcess": true,
  "addresses": [ "the address created for the wallet" ]
}
```

If you requested a _seedAccount_ with _polling_ set to true:
```
Header -> location : the url to poll for the result
Response code 202
{
  "succcess": true,
  "addresses": [ "the address created for the wallet" ]
}
```