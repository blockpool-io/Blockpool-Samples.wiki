# BiT Wallet

Blockchain has traditionally been all about coins and BiT Wallet provides the interface to get the most out of this element of the blockchain.

## Contract

*ALL* of the end points are behind BiT User Control and require the following headers to be set:

- authtoken : this is the token provided on log in via _BiT User Control_
- authuser :  this is the username used to authenticate via _BiT User Control_

To see the matrix of supported currencies and what works for each, please [click here](BiT_Wallet_Currency_Matrix)

### Endpoints:

[Create a new wallet](BiT_Wallet_Secure_Endpoints_Create)
[Create a new wallet](BiT_Wallet_Secure_Endpoints_Create_Silo)

[Get all addresses for an account](BiT_Wallet_Secure_Endpoints_All_Addresses)

[Get balance for an account](BiT_Wallet_Secure_Endpoints_Balance)

[Generate one time key for wallet actions](BiT_Wallet_Secure_Endpoints_OneTimeKey)

[Send funds from one wallet to another](BiT_Wallet_Secure_Endpoints_Send_Funds)

[Polling for state of sent funds](BiT_Wallet_Secure_Endpoints_Polling) *currently disabled*
