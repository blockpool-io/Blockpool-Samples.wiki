## Contract

*ALL* of the end points marked [SECURED](BiT_Generic_Authentication) are behind BiT User Control and require the following headers to be set:

- authtoken : this is the token provided on log in via _BiT User Control_
- authuser :  this is the username used to authenticate via _BiT User Control_

We currently support ADC and BPL. the contracts are identical just swap in _adc_ or _bpl_ to the uri where relevant.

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
      bitid: the bit user id to send funds to (adc),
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

### Send coins from one wallet to another within ADC [SECURED](BiT_Generic_Authentication)

_uses the authentication information provided for the bit user control authentication_

The initial stage of BiT caches based on interactions between two account. So between Account 1 and Account 2 and **separately** between Account 1 and Account 3.
The system tracks "chatter" between the two addresses and once **both** that _chatterAmount_ is greater than the _chatterCacheLimit_ *and* there is a total positive
coin balance to be transferred then the system will persist this into the actual wallet via an RPC call.

###### Gotchas

- The limitation with the current implementation is with one master account and many child destination accounts the **overall** chatter for that one master account will
quickly exceed the _chatterCacheLimit_ but spread across many caches and therefore the actual wallet will become out of sync by a huge number of coins very quickly. An important
future improvement is to track the _totalCachedForAccount_ even if across many different _relationshipCache_ objects and flush them based on another limit, maybe double the
standard _chatterCacheLimit_.

#### Request

```
PUT -> /wallet/adc?polling=false
PUT -> /wallet/bpl?polling=false

{
  params : {
      originAccount: an account name to originate the funds from,
      bitid: the bit user id to send funds to (adc),
      address: an adc address,
      email: a registered email for bit
    },
  "amount": "20",
  "comment": "some comment you want stored"
}
```

query string parameter _polling_ when set to 'false' will carry out all sending of funds within the same request rather than redirecting as described below.

you MUST provide either _bitid_ or _address_ or _email_ the request will be rejected

if you provide _originAccount_ then we will send from that, however it must tie in with the _bitid_ provided in the auth headers. If you do not provide _originAccount_ then we will use your main account for that user

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
  success: false,
  message: "cannot process non-positive amount",
  stack: null
}
```
```
Response code 500
{
  success: false,
  message: "error reading wallet from database: { account name }",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "Error creating transaction record",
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

##### The following responses are only valid if you set _polling_ to _false_

```
Response code 500
{
  success: false,
  message: "we have had an error getting the transaction from the database - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "transaction id not recognised - without using the queue",
  stack: null
}
```
```
Response code 500
{
  success: false,
  message: "we had an error setting the transaction to popped - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "error reading wallet from database: { account name } - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "Error connecting to RPC - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "error stashing the cache - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "error calculating currently cached balance - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "insufficient funds in origin account - without using the queue",
  stack: null
}
```
```
Response code 500
{
  success: false,
  message: "we had an error setting the transaction to processing - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "Error reading current cache - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "We had an error during fund sending and no funds have been sent, but also the cache has not been updated; this is a disaster! - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "We had an error during fund sending and no funds have been sent however the cache has been updated - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "An error occurred saving the cache however the transactions have been sent - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "An error occurred saving the new balances however the transactions have been sent - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "An error occurred saving the cache - without using the queue",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "invalid account in transaction - without using the queue",
  stack: null
}
```
```
Response code 500
{
  success: false,
  message: "we had an error setting the transaction to processed - without using the queue",
  stack: { an error stack }
}
```

##### Success

##### if _polling_ is _false_

```
Response code 200
{
  success : true
}
```

##### if _polling_ is _true_

```
Response code 202
{
  success : true
}
```

### Polling endpoint for sending of funds [SECURED](BiT_Generic_Authentication)

If you do not pass ?polling=false with _create new wallet_ or _send funds_ requests then the system will utilise a message queue to decouple the original request from a potentially
long running process. In this case the url to redirect to is returned in the _headers_ collection as described above.

#### Request

```
GET -> wallet/adc/polling/{ pendingId }
GET -> wallet/bpl/polling/{ pendingId }
```
#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
    success: false,
    message: "error getting message from database",
    stack: { an error stack }
}
```
```
Response code 500
{
    success: false,
    message: "something went wrong while processing the message", // TODO: store the message error message to return here
    stack: null // TODO: store the message error stack to return here
}
```
```
Response code 404
{
    success: false,
    message: "this message does not exist",
    stack: null
}
```

##### Success

If message is still pending:

```
Response code 304
{
    success: false,
    status: "current status of message"
}
```

If message processed:

```
Response code 200
{
    success: true
}
```