These endpoints work off your default account.

Currently we support BTC and ADC on these endpoints.

```
PUT -> /wallet/external/{currency}/makepayment

{
  amount: value of expected incoming transfer
  initialCallbackUrl: the webhook on your site which we will call to when the payment hits the chain
  confirmationCallbackUrl: the webhook on your site which we will call to when the payment reaches sufficient confirmations
}
```