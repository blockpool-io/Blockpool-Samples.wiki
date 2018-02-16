This is a suite of endpoints designed to allow an organisation to take advantage of BiT authentication and the roaming web wallet.

Every endpoint is secured by two stage api keys. You must use your publicapikey and a hashed version of your private api phrase, with every request. The private phrase must be kept secret; this api is not suitable for single page applications as that would force you to store your private phrase in publicly accessible javascript files.

[Here are instructions for building the header for all your requests.](BiT_Organisation_two_factor_secured)

All urls within this documentation are for our test system.

[User Management](BiT_Organisation_user_management)

[Wallet Management](BiT_Organisation_wallet_management)

[Transactions](BiT_Organisation_transactions)

## Wallet management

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