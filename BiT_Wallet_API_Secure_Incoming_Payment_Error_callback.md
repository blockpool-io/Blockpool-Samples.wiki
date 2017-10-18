In the case that an expected payment enters an error state we will POST back to the _errorCallbackUrl_ provided when the payment expectation was set.

### Response

```
{
  success: false,
  errorType: 'underpayment',
  message: "Received :x and expected :y. Please send :z to :originalSingleUseAddress to complete the sale.",
  png: result,
  address: address,
  brandLabel: "brand defined label",
  brandMessage: "brand defined message",
  receivedAmount: number with received value,
  expectedAmount: number with expected value
}
```

**note** the _receivedAmount_ increments so it reflects the current received balance for this payment.