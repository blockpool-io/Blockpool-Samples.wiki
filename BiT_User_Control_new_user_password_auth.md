# Register a new user using password authentication

Within this page are all the requests you need to create a new user for BiT User Control.

## Request

Below is the minimum required to register a user. Additional information fields may be added and will be referenced.

```
POST -> /usercontrol

{
  "email": "valid contact email",
  "password": "valid password"
}
```

### Error Responses codes

#### 400

- missing required fields

#### 401

- passwords do not match; cannot continue
- you already have federated authentication set up for BiT on this email address. To add a password please log in using your existing credentials

#### 409

- email is already taken

#### 500

- failed creating new user
- failed writing new user to db
- error sending email

### Error Response Object

```
{
   success: false,
   message: 'message'
}
```


### Success

The user is automatically logged in

```
Response code : 200
{
   success: true,
   message: "user is now logged in",
   user: { the user object },
   token: a string token to use in auth headers,
   roles: [roles set up for this user],
   auth: whether this user has facebook, twitter and or password authentication,
   timeout: how long this authentication will last for, in ms
}
```

If a user registers for an account with the same email but a different password then the "invalid password" response from the log in process will be returned.

On successful registration we also send a confirmation email as certain functions are blocked until we have confirmed the user's contact details.