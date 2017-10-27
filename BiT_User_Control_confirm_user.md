Once an account is successfully created the user will need to confirm that account. See below.

### Confirm an account

The user must provide a valid email address for the account. We confirm this by sending an email containing a hash combined with the callbackUrl you provide. You will need to accept this request (a GET) and then pass on the hash you extract from the url to the following end point

#### Request

```
PUT -> /usercontrol/confirm/{hash}
```

#### Response

The following responses are valid:

##### Error states

```
Response code : 500
{
    success: false,
    message: "Failed getting user from db",
    stack: { an error stack }
 }
```
```
Response code : 500
{
    success: false,
    message: "Failed to confirm user",
    stack: { an error stack }
 }
```
```
Response code : 404
{
    success: false,
    message: "this user does not exist",
    stack: null
}
```
##### Success
```
Response code : 200
{
    success: true,
    message: "User can now log in"
}
```