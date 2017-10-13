### Polling endpoint for sending of funds [SECURED](BiT_Generic_Authentication)

*Please note - you do not need to provide the _coin_ part of the url for polling as you do for all other wallet endpoints*

If you do not pass ?polling=false with _create new wallet_ or _send funds_ requests then the system will utilise a message queue to decouple the original request from a potentially
long running process. In this case the url to redirect to is returned in the _headers_ collection as described above.

#### Request

```
GET -> wallet/polling/{ pendingId }
GET -> wallet/polling/{ pendingId }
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