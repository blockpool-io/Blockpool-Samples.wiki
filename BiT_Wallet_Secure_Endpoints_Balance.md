### Get balance for wallet [SECURED](BiT_Generic_Authentication)

_uses the authentication information provided for the bit user control authentication_

There are currently two levels of caching on the balances in BiT.

1. Balance caching
2. Wallet Chatter caching

##### 1. Balance caching

To prevent load on the RPC the BiT will cache it's _balance_ with an expiry of 60 seconds.

##### 2. Wallet Chatter caching

This mimics a cold wallet. Every transaction is saved into a _walletCache_ which has a composite key of _originAccount_ and _destinationAccount_. While the _chatterAmount_ remains below the _chatterCacheLimit_
no transactions will be sent to the RPC. The get balance call will, however, include this cached amounts in its response.

#### Request

```
POST -> /wallet/adc/balance
POST -> /wallet/bpl/balance

{
params : {
      bitid: the bit user id to get the balance for,
      address: an adc address,
      email: a registered email for bit
    }
}
```

_params_ is optional. If you do not provide it you will search using the credentials provided for BiT User Control. If _params_ is provided you must provide ONLY ONE of the options.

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
Response code 500
{
  success: false,
  message: "Error connecting to RPC",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "error stashing the cache",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "error calculating currently cached balance",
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
  account: "uniqueNameForThisAccount",
  addresses: ["all", "the", "addresses", "for", "this", "account"],
  balance: 10.00011,
  hasCaches: true / false
}
```