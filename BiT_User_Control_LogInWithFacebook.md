# Logging in via Facebook Authentication

We have designed this to be as simple to implement as possible, but to require checks and balances to protect you and us against Man in the Middle attacks.

The process is as follows:

## Get the log in link to display on your site

For this to work you MUST have set up your API callbacks via your API page on the BiT Client website.

### Request

```
GET -> /usercontrol/facebook/login
```

### Responses

The following responses are valid:

#### Error states

```
Response Code 403
{
    success: false,
    message: "API Key missing from header",
    stack: err
}
```

```
Response Code 403
{
    success: false,
    message: "invalid api key",
    stack: err
}
```

#### Success state:

If the user has an account but has not yet verified their email address you will be sent to the _successfulRegistrationCallbackUrl_ that you have set up on your API settings page, but with the optional queryparameter of _?new=false_. If you detect that parameter and it is set to false then you should consider displaying a suitable message to the user.

```
Response Code 200
{
    url: "the url to send people to so that they can authorise with facebook"
}
```

At this point the log in process occurs outside of your control. There are, however, some endpoints (as described above) that are required for you to set up and provide to us. The only one that counts for login is "successfulLoginCallbackUrl".

## successfulLoginCallbackUrl

This is the endpoint which we will call back to once the authentication process via BiT User Control and Facebook is completed. We will pass back the userid and token via the following format:

```
   your\url\here\{userid}\{token}
```

At this point you have sufficient information to confirm authentication however the token we return at this point has a very short validity period. We *strongly* recommend that you make use of the following Check Login process to receive a confirmed token with a longer validity period.

## Check Login

You will have received the userId and token in the previous callback, in the url as described. To exchange the short-lived token for one with a normal expiry time (matched to the shorter of our standard expiry, or that of Facebook) you should call the following endpoint, secured as usual with userId and token in the auth headers

```
GET -> /usercontrol/check
```

This will result in either an error response (potentially protecting both of us from Man in the Middle attacks) or a success response with a new token which has a longer life.

### Responses
 The following responses are valid:

#### Error state

```
Response Code 500
{
    success: false,
    message: "failed inflating user",
    stack: err
}
```
```
Response Code 400
{
    success: false,
    message: "invalid user",
    stack: err
}
```

#### Success state

```
Response Code 200
{
    success: true,
    message: "User is now logged in",
    user: { the user object },
    token: a string containing your new token,
    roles: [an array of roles]
}
```