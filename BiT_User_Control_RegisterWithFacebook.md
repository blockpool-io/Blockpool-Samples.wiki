# Allowing a user to register using Facebook for their Authentication

Your UI should offer the choice of registering both with email address and password, or email address and Facebook Login.

We specifically use the email address a user provides to automatically link together disparate federated log ins, and we do not collect email addresses from any federated log in provider, so it is important to allow the user to provide whatever email address they provide. Pre-filling the form with an email address your system is aware of is acceptable but it is always recommended to highlight the option to change this for BiT registration.

If a user has already registered with the email address they provide then the system will request authentication with that original method before allowing Facebook authentication to be added to the account. Please read on for all options.

## Brand new user path

### Set up registration request

#### Request

```
POST -> /usercontrol/facebook
{
  "email": "user's email address,
  password: "provided optionally if you are associating an existing account within BiT"
}
```

_callbackurl_ needs to be a POST endpoint set up to accept the following payload

```
Response code : 201
{
  "success": true,
  message: "User created. Email sent to user for confirmation"
}
```

#### Response

The following responses are valid:

###### Error states

```
Response code : 400
{
    success: false,
    message: "you must provide an email address",
    stack: null
 }
```

```
Response code : 409
{
    success: false,
    message: "email already taken",
    stack: null
 }
```

This _409_ will be returned if the user has a pending BiT registration with no other authentications provided

```
Response code : 401
{
    success: false,
    message: "You already have password authentication set up for BiT on this email address",
    stack: null
 }
```

This _401_ will be returned if the user already has a BiT account set up with password authentication. You should prompt the user for a password (and also allow for the forgotten password process). You can call back to the same endpoint, providing the password this time.

```
Response code : 401
{
    success: false,
    message: "You already have facebook authentication set up for BiT on this email address",
    location: The location you can redirect to if you wish to seamlessly log the person in,
    stack: null
 }
```

This _401_ will be returned if the user already has a BiT account set up with facebook authentication. It contains location information (in both a headers['location'] and in the location property on the response) which you can use to redirect to if you want to seamlessly log the user in.

```
Response code : 500
{
    success: false,
    message: "an error occurred",
    stack: { an error stack }
 }
```

###### Success states

```
Response code : 201
{
  "success": true,
  "location": "the same as the location header"
}
Header "location" set with redirect uri
```

Once you have the 201, redirect your UI to that URI; this is the Facebook authentication page which is provided by them for this purpose.

Facebook will then communicate with the BiT and you will receive the POST as described above.

As we always confirm a new user email address at this point the user needs to check their  email to confirm they have given a valid contact detail. You can control by providing the _emailCallBackUrl_ when you first trigger the registration process. If you choose to do this then you must make a call as follows from your own code. Otherwise the UI will be pointed to the BiT Microsite for confirmation.


### Confirming User Email

#### Request

```
PUT -> /usercontrol/confirm/{hash}
```

The {hash} will be provided to you as the final parameter in the call to your uri, in the same structure as this call.

#### Response

The following responses are valid

##### Error states

```
Response code : 404
{
    success: false,
    message: "this user does not exist",
    stack: null
}
```

```
Response code : 500
{
    success: false,
    message: "Failed confirming user",
    stack: { an error stack }
}
```

##### Success states

```
Response code : 200
{
  "success": true,
  "message": "User can now log in"
}
```