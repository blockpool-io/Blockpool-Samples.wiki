# Welcome to the BiT wiki!

Within these pages we will describe how to work with and implement BiT within your application.

The BiT consists of the following plugins. Please click through to discover the contract.

## Authentication

The plugins marked [SECURED](BiT_Generic_Authentication) below have some generic information that you should be aware of. To read more [please click here...](BiT_Generic_Authentication)

## Plugins

### BiT User Control [API SECURED](BiT_API_Authentication)

BiT User Control allows you to create and maintain your secure access to the rest of the BiT. To read more [please click here...](BiT_User_Control)

### BiT Wallet [SECURED](BiT_Generic_Authentication)

The BiT Wallet is the classic blockchain solution within BiT. To read more [please click here...](BiT_Wallet)

### BiT Wallet (API Insecure endpoints)

There are some endpoints on the BiT Wallet which are secured with API tokens. To read more [please click here...](BiT_Wallet_API_Insecure)

### BiT Locations [SECURED](BiT_Generic_Authentication)

BiT Locations ties geo location together with the blockchain. To read more [please click here...](BiT_Locations)

### BiT Integrator [SECURED](BiT_Generic_Authentication) and [API SECURED](BiT_API_Authentication)

BiT Integrator allows rewards to be earned via social media integrations.

Facebook integration requires a user to have linked their BiT User Control account with a valid Facebook account. To read more [please click here...](BiT_Integrator_Facbeook)

Twitter integration does not require the user to link their account however the user does need to follow the brand twitter account you set up, and provide us with their twitter handle. To read more [please click here...](BiT_Integrator_Twitter)

## Example flows

This section contains advice to help people get the system running locally, and make use of all the power of the BiT while developing.

[How to test BiT Wallet secured endpoints in POSTMAN](BiT_Examples_Combining_User_Control_With_Wallet)

## Development hints

### Git branch strategy

Our strategy for branching is simple:

master -> code that is currently live
integration -> code that is on the integration environment for external testing
development -> the latest bleeding edge code
{feature} -> we also work in feature branches for specific development, branched from latest pull of development

There may be more branches added in the future. This is it for now