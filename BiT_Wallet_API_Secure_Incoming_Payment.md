These endpoints work off your default account, set up within your my.blockpool api page.

Currently we support btc and adc on these endpoints.

### Request

```
PUT -> /wallet/external/{currency}/makepayment

{
  amount: value of expected incoming transfer,
  brandLabel : optional label to embed in QR code to display on transaction explorer,
  brandMessage : optional message to embed in QR code to display on transaction explorer,
  initialCallbackUrl: the webhook on your site which we will call to when the payment hits the chain
  confirmationCallbackUrl: the webhook on your site which we will call to when the payment reaches sufficient confirmations
  errorCallbackUrl: the webhook that the BiT will call in the event of an error,
  clientForeignKey: optional reference to use to tie this with a BiT Rewards Association
}
```

### Response

These are the expected responses

#### Error states

```
Response code 500

{
  success: false,
  message: "missing required attributes on payload. Must provide amount, initialCallbackUrl and confirmationCallbackUrl.",
  stack: null
}
```

```
Response code 500

{
  success: false,
  message: "something went wrong generating a new receiving address",
  stack: null
}
```

```
Response code 500

{
  success: false,
  message: "something went wrong creating the QR cod",
  stack: null
}
```

#### Success states

```
Response code: 200
{
  success: true,
  png: result.body,
  address: address,
  label: { some label provided by you in setup },
  message: { some message provided by you in setup },
  queryString: the string that is encoded in the QR code
}
```

## error callback

In the case of an issue with the payment we will call the errorcallbackurl. [click for details...](BiT_Wallet_API_Secure_Incoming_Payment_Error_callback)