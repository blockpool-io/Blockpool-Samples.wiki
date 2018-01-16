# Register a new user with Twitter authentication

Your UI should offer the choice of registering both with email address and password, or email address and Twitter Login.

We specifically use the email address a user provides to automatically link together disparate federated log ins, and we do not collect email addresses from any federated log in provider, so it is important to allow the user to provide whatever email address they provide. Pre-filling the form with an email address your system is aware of is acceptable but it is always recommended to highlight the option to change this for BiT registration.

## Request

```
POST -> /usercontrol/twitter
{
  "email": "user's email address"
}
```
### Error Responses codes

#### 400

- you must provide an email address
- the system could not complete your request

#### 401

- You already have password authentication set up for BiT on this email address. To add a password please log in using your existing credentials
- You already have federated authentication set up for BiT on this email address. To add a twitter account please log in using your existing credentials

#### 409

- email is already taken

#### 500

- Failed creating new user
- Error redirecting to Twitter
- an error occured

### Success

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

If the user confirms via Twitter then the user will automatically be logged in. We also send a confirmation email as certain functions are blocked until we have confirmed the user's contact details.