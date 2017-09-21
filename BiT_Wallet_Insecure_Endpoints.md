The insecure endpoints do not require any authentication headers.

### Inform the BiT of an incoming payment

#### Request

This will inform the BiT to look out for an incoming payment into a wallet, and return a QR code (and the elements that went into making up the code) for display on the shop front. Currently it is ONLY set up to work with OLI. *Eventually we will need to integrate this with the products database*.

```
PUT -> /wallet/external/btc/makepayment
{
  "amount": integer amount,
  "callbackurl": the callback url the shop is listening on to confirm payment
}
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
  success: false,
  message: "missing required attributes on payload. Must provide amount and callbackUrl.",
  stack: null
}
```
```
Response code 500
{
  success: false,
  message: "something went wrong generating a new receiving address",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "Error creating message record",
  stack: { an error stack }
}
```
```
Response code 500
{
  success: false,
  message: "something went wrong creating the QR code",
  stack: { an error stack }
}
```


##### Success

```
Response code 201
{
  success: true,
  png: a raw png file,
  address: the btc address to send funds to,
  label: "oli-bjork-001",
  message: "Buying the awesome new Bjork album"
}
```