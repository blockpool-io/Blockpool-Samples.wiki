# Generic Authentication Responses

## Contract

All secured endpoints require the following header fields to be set:

- authtoken : this is the token provided on log in via _BiT User Control_
- authuser :  this is the username used to authenticate via _BiT User Control_

### Error Responses

#### authtoken in  header not valid

```
Response code 401
{
    success: false,
    message: "invalid access token",
    stack: { an error stack }
}
```

#### authtoken techincally valid but authuser in header does not match user in token

This is almost certainly a fraudulent attempt. We should be looking to monitor these and intelligently responding

```
Response code 403
{
    success: false,
    message: "invalid access token",
    stack: { an error stack }
}
```