# Logging in via Twitter Authentication

We have designed this to be as simple to implement as possible, but to require checks and balances to protect you and us against Man in the Middle attacks.

The process is as follows:

## Get the log in link to display on your site

For this to work you MUST have set up your API callbacks via your API page on the BiT Client website.

### Request

```
GET -> /usercontrol/twitter/url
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

```
Response Code 500
{
    success: false,
    message: "Something went wrong getting twitter log in url",
    stack: err
}
```

#### Success state:

If the user has an account but has not yet verified their email address you will be sent to the _successfulRegistrationCallbackUrl_ that you have set up on your API settings page, but with the optional queryparameter of _?new=false_. If you detect that parameter and it is set to false then you should consider displaying a suitable message to the user.

```
Response Code 200
{
    url: "the url to send people to so that they can authorise with twitter"
}
```

Please be aware that this url is time limited, by Twitter. This is outside of our control.

At this point the log in process occurs outside of your control. There are, however, some endpoints (as described above) that are required for you to set up and provide to us. The only one that counts for login is "successfulLoginCallbackUrl".

## successfulLoginCallbackUrl

This is the endpoint which we will call back to once the authentication process via BiT User Control and Facebook is completed. We will pass back the userid and token via the following format:

```
   your\url\here\{userid}\{token}
```

At this point you have sufficient information to confirm authentication however the token we return at this point has a very short validity period. We *strongly* recommend that you make use of the following Check Login process to receive a confirmed token with a longer validity period.