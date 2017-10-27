# Allowing a user to register using Twitter for their Authentication

Your UI should offer the choice of registering both with email address and password, or email address and Twitter Login.

We specifically use the email address a user provides to automatically link together disparate federated log ins, and we do not collect email addresses from any federated log in provider, so it is important to allow the user to provide whatever email address they provide. Pre-filling the form with an email address your system is aware of is acceptable but it is always recommended to highlight the option to change this for BiT registration.

If a user has already registered with the email address they provide then the system will refuse the registration request and prompt for the already extant authentication. You should also offer a "remind me" method to send a prompt email to the registered address with details of their existing authentication settings.

## Brand new user path

### Set up registration request

#### Request

```
POST -> /usercontrol/twitter
{
  "email": "user's email address"
}
```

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
Response code : 500
{
  success: false,
  message: "Failed creating new user",
  stack: err
}
```

```
Response code : 500
{
  success: false,
  message: "Error redirecting to Twitter",
  stack: err
}
```

```
Response code : 500
{
  success: false,
  message: "An error occurred",
  stack: err
}
```

```
Response code : 400
{
  success: false,
  message: "the system could not complete your request",
  stack: err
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

```
Response code : 400
{
    success: false,
    message: "you must provide an email address",
    stack: null
 }
```

```
Response code : 401
{
    success: false,
            message: "You already have password authentication set up for BiT on this email address. To add a password please log in using your existing credentials."
 }
```

```
Response code : 401
{
    success: false,
            message: "You already have federated authentication set up for BiT on this email address. To add a password please log in using your existing credentials."
 }
```

This _401_ will be returned if the user already has a BiT account set up with facebook authentication. It contains location information (in both a headers['location'] and in the location property on the response) which you can use to redirect to if you want to seamlessly log the user in.

###### Success states

```
Response code : 200
{
  "success": true,
  "message": "You already have twitter authentication set up on this email address",
  "location": "the same as the location header"
}
Header "location" set with redirect uri
```

```
Response code : 201
{
  "success": true,
  "location": "the same as the location header"
}
Header "location" set with redirect uri
```

Once you have the 201, redirect your UI to that URI; this is the Twitter authentication page which is provided by them for this purpose.

Twitter will then communicate with the BiT and you will receive the POST as described above.

As we always confirm a new user email address at this point the user needs to check their  email to confirm they have given a valid contact detail. You can control by providing the _emailCallBackUrl_ when you first trigger the registration process. If you choose to do this then you must make a call as follows from your own code. Otherwise the UI will be pointed to the BiT Microsite for confirmation.