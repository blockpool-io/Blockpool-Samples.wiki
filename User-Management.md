
## User Management

### Creating a new user that is associated with your application

*grant required 'authenticate'*

```
POST -> https://test.bit.blockpool.io/organisations/users

{
  email: string,
  password: string
}
```

Will either create the user with the email address and password provided, or validate an existing user. You will know if it is a new user because the response code will be 200 for existing and 201 for new.

Response body will be:

```
{
  success: true,
  bitid: 'unique user id for our system'
}
```

You will need to store the bitid as it is necessary for all future communications.

### Getting user details

*grant required 'authenticate'*

```
GET -> https://test.bit.blockpool.io/organisations/users/:bitid
```

This makes use of the bitid you received in the first call. It will only return data if you have previously associated the user with the public and private apikeys passed in the header as described above.

Reponse is:

```
{
  success: true,
  userEmail: 'email address associated with this bitid',
  allWallets: [
    {
       currency: 'the ticker for the currency as a three letter code, lower case',
       id: 'the silo id - important for interacting with this silo'
       siloLabel: 'the string label given the silo by the user',
       dateCreated: 'when the silo was created',
       buckets: [] <- 'an empty array currently',
       addresses: [] <- 'an array of addresses for the silo to be used for receiving addresses',
       balance: {
         confirmed: a float representing the available to spend balance of the silo,
         unconfirmed: a float representing the unavailable to spend balance of the silo,
         cachedDate: the date at which these numbers are valid,
         hasErrors: true if an error occurred generating the balance,
         errorMessage: contains an error message if there was an error,
         transactionFee: a float representing the service fee for sending funds for this currency
       }
    }
  ]
}
```