# Register a new user with Facebook authentication

Your UI should offer the choice of registering both with email address and password, or email address and Facebook Login.

We specifically use the email address a user provides to automatically link together disparate federated log ins, and we do not collect email addresses from any federated log in provider, so it is important to allow the user to provide whatever email address they provide. Pre-filling the form with an email address your system is aware of is acceptable but it is always recommended to highlight the option to change this for BiT registration.

If an email address is already registered with BiT, with a different authentication method, it will be rejected. 

## Request

```
POST -> /usercontrol/facebook
{
  "email": "user's email address
}
```

### Error Responses codes

#### 400

- you must provide an email address
- the system could not complete your request

#### 401

- you already have password authentication set up on this email address. To add a password please log in using your existing credentials
- you already have federated authentication set up on this email address. To add a faccbook account please log in using your existing credentials

#### 409

- email is already taken

#### 500

- an error occured
- failed creating new user

### Error Response Object

```
{
   success: false,
   message: 'message'
}
```


### Success

```
Response code : 200
{
  "success": true,
  "message": "You already have facebook authentication set up on this email address",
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

Once you have the 201, redirect your UI to that URI; this is the Facebook authentication page which is provided by them for this purpose.

Facebook will then communicate with the BiT and the system will redirect back to the correct Url as set up in your BiT User Control Api Key Setup Page.

If the user confirms via Facebook then the user will automatically be logged in. We also send a confirmation email as certain functions are blocked until we have confirmed the user's contact details.