# Welcome to the BiT wiki!

Within these pages we will describe how to work with and implement BiT within your application.

We now support versioning of the API. Our pattern will be; when we release a new major version of BiT we will mark any endpoints in the old contract that have been removed as "Deprecated" and will add a Deprecation-Warning header, with a relevant message. We will also publish a list on these docs of all endpoints that will be removed in the documents for the old version and will mark them as Deprecated in their relevant documentation. We will provide plenty of warning via these pages when our support for an old version is removed.

The BiT consists of the following plugins. Please click through to discover the contract.

## Authentication

The plugins marked [SECURED](BiT_Generic_Authentication) below have some generic information that you should be aware of. To read more [please click here...](BiT_Generic_Authentication)

## Plugins

### BiT User Control [API SECURED](BiT_API_Authentication)

BiT User Control allows you to create and maintain your secure access to the rest of the BiT. To read more [please click here...](BiT_User_Control)

### BiT Wallet Utilities
Most of BiT Wallet requires an API key to access, however these end points are available to all. To read more [please click here...](BiT_Wallet_Utilities)

### BiT Wallet [SECURED](BiT_Generic_Authentication)

The BiT Wallet is the classic blockchain solution within BiT. To read more [please click here...](BiT_Wallet)

### BiT Wallet (API Secure endpoints)

There are some endpoints on the BiT Wallet which are secured with API tokens. To read more [please click here...](BiT_Wallet_API_Secure)

### BiT Locations [SECURED](BiT_Generic_Authentication)

BiT Locations ties geo location together with the blockchain. To read more [please click here...](BiT_Locations)

### BiT Rewards [API SECURED](BiT_API_Authentication)

BiT Rewards allows rewards to be earned via social media interactions. To read more [please click here...](BiT_Rewards)

## Example flows

This section contains advice to help people get the system running locally, and make use of all the power of the BiT while developing.

[How to test BiT Wallet secured endpoints in POSTMAN](BiT_Examples_Combining_User_Control_With_Wallet)
