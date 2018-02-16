This is a suite of endpoints designed to allow an organisation to take advantage of BiT authentication and the roaming web wallet.

Every endpoint is secured by two stage api keys. You must use your publicapikey and a hashed version of your private api phrase, with every request. The private phrase must be kept secret; this api is not suitable for single page applications as that would force you to store your private phrase in publicly accessible javascript files.

[Here are instructions for building the header for all your requests.](Adding-the-two-factor-authentication-headers)

All urls within this documentation are for our test system.

[User Management](User-Management)

[Wallet Management](BiT_Organisation_wallet_management)

[Transactions](BiT_Organisation_transactions)