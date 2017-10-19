In the case that an expected payment enters an error state we will POST back to the _errorCallbackUrl_ provided when the payment expectation was set.

### Response

```
{
  success: false,
  errorType: 'underpayment',
  message: "Received :x and expected :y. Please send :z to :originalSingleUseAddress to complete the sale.",
  receivedAmount: number with received value,
  expectedAmount: number with expected value,
  remainingAmount: number with remaining balance,
  transactionId: unique key to use to request a new QR code for payment of balance
}
```

**note** the _receivedAmount_ increments so it reflects the current received balance for this payment.

When you receive this you will want to prompt the user to pay the balance. You can use the transactionId received to generate a new QR code, for the currently due balance, by using the [call defined here](BiT_Wallet_API_Secure_Incoming_Payment_Get_QR_Code_for_existing_payment)