## Sending funds

*grant required 'thirdPartySiloImplicit'*

There are two methods of addressing the destination of funds you are sending from a wallet you control.

1. bitid and walletid of another wallet you control
2. address to any wallet of that currency

### Sending funds to another wallet you control

```
POST -> https://test.bit.blockpool.io/organisations/transactions/:ticker

{
  origin : {
    bitid : origin user id,
    walletid : origin wallet Id
  },
  destination : {
    bitid : destination user id,
    walletid : destination wallet id
  },
  amount : amount to send,
  comment : optional comment
}
```

the /:ticker is the three letter currency code for the wallet you wish to create.

This call will confirm that both origin and destination wallets are associated to your application. If they are, and there is sufficient funds to cover the transaction, then it will be immediately completed and a response will be sent back with the transaction confirmation code.

```
{
  success : true,
  transactionid : 'the transaction id of the successful transfer'
}
```

### Sending funds to any address

```
POST -> https://test.bit.blockpool.io/organisations/transactions/:ticker

{
  origin : {
    bitid : origin user id,
    walletid : origin wallet Id
  },
  destination : {
    address : relevant destination address
  },
  amount : amount to send,
  comment : optional comment
}
```

the /:ticker is the three letter currency code for the wallet you wish to create.

This call will confirm that the origin and wallet is associated to your application. If it is, and there is sufficient funds to cover the transaction, then it will be immediately completed and a response will be sent back with the transaction confirmation code.

The destination address must be a valid address; we cannot guarantee to check and prevent sending coins to an invalid address. If this occurs those coins will be lost.

```
{
  success : true,
  transactionid : 'the transaction id of the successful transfer'
}
```