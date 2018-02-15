You will need to create an "application" via the myBlockpool UI to complete this stage. There are three levels of access that you can request. Different end points will require you to have different "grants" for the apikey.

Your public api key will look something like this:

- 5d5cde8c-088f-48b6-85e2-8b766a30a7f7

Your Private key will look something like this:

- fish long next bullet ghost behind process illegal end basic gym post

You should pass the public api key in the request header with the key "apipublickey".

You then need to hash the private key using bcrypt as follows:

```
bcrypt.genSalt(10, (err, salt) => {
  bcrypt.hash('your private key as the example above', salt, (err, apihashedkey) => {
    // you can now add the hashed api key to the headers of the request
  }
```

The private key, after hashing, should be passed in the request header with the key "apihashedkey".