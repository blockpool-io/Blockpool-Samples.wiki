### Creating a new wallet associated with your organisation

*grant required 'thirdPartySiloImplicit'*

```
POST -> https://test.bit.blockpool.io/organisations/wallets/:ticker

{
  bitid: 'the user id collected by the call above'
}
```

the /:ticker is the three letter currency code for the wallet you wish to create.

This call will create a new wallet, or return an existing one, for the specified user, currency and your application.

```
{
  success : true,
  walletid : 'the unique id for this wallet'
}
```

You must store that wallet id, associated with the bitid and ticker, as you will need all three to interact further with the wallet.