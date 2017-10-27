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