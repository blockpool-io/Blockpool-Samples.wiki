# Confirm an account

The user must provide a valid email address for the account. We confirm this by sending an email containing a hash combined with the callbackUrl you provide. You will need to accept this request (a GET) and then pass on the hash you extract from the url to the following end point.

## Request

```
PUT -> /usercontrol/confirm/{hash}
```

### Error Responses codes

#### 404

- this user does not exist

#### 500

- Failed to confirm user
- Failed getting user from db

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
    success: true,
    message: "User can now log in"
}
```