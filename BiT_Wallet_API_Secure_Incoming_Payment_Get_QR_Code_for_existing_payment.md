This call will return you a QR code response for the transaction Id you are supplying.

```
GET -> /wallet/external/:currency/makepayment/:transactionId
```

### Expected Responses

#### Error States

```
Response Code 500

{
  success: false,
  message: 'No matching transaction found'
}
```

```
Response Code 500

{
  success: false,
  message: 'Payment already completed'
}
```

#### Success states

