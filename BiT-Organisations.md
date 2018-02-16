This is a suite of endpoints designed to allow an organisation to take advantage of BiT authentication and the roaming web wallet.

Every endpoint is secured by two stage api keys. You must use your publicapikey and a hashed version of your private api phrase, with every request. The private phrase must be kept secret; this api is not suitable for single page applications as that would force you to store your private phrase in publicly accessible javascript files.

[Here are instructions for building the header for all your requests.](BiT_Organisation_two_factor_secured)

All urls within this documentation are for our test system.

[User Management](BiT_Organisation_user_management)

[Wallet Management](BiT_Organisation_wallet_management)

[Transactions](BiT_Organisation_transactions)