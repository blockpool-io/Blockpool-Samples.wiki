Almost all of our endpoints are secured by an apikey, accessible from within the api section of my.blockpool.io. You must provide the relevant key for the service otherwise your requests will be rejected. For example an api key for BiT Wallet will not authenticate a BiT User Control request.

The api key must be provided in the request headers using the key _apikey_.