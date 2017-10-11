## Contract

*ALL* of the end points marked [SECURED](BiT_Generic_Authentication) are behind BiT User Control and require the following headers to be set:

- authtoken : this is the token provided on log in via _BiT User Control_
- authuser :  this is the username used to authenticate via _BiT User Control_

We currently support ADC, BPL, BTC. the contracts are identical just swap in _adc_ or _bpl_or _btc_ to the uri where relevant.

### Endpoints:

[Create a new wallet](BiT_Wallet_Secure_Endpoints_Create)

[Get all addresses for an account](BiT_Wallet_Secure_Endpoints_All_Addresses)

[Get balance for an account](BiT_Wallet_Secure_Endpoints_Balance)

[Send funds from one wallet to another](BiT_Wallet_Secure_Endpoints_Send_Funds)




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