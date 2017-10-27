Within this page are all the requests you need to create a new user for BiT User Control.

### Register a new user

#### Request

Below is the minimum required to register a user. Additional information fields may be added and will be referenced.

```
POST -> /usercontrol

{
  "email": "valid contact email",
  "password": "valid password"
}
```

#### Response

The following responses are valid:

##### Error states
```
Response code : 500
{
    success: false,
    message: "invalid characters in account name",
    stack: { an error stack }
 }
```
```
Response code : 500
{
    success: false,
    message: "Failed writing new user to db",
    stack: { an error stack }
 }
```
```
Response code : 500
{
    success: false,
    message: "Failed creating new user",
    stack: { an error stack }
}
```
```
Response code : 500
{
    success: false,
    message: "Failed creating new user",
    stack: { an error stack }
}
```

```
Response code : 409
{
    success: false,
    message: "email is already taken",
    stack: null
}
```

```
Response code : 401
{
    success: false,
    message: "You already have federated authentication set up for BiT on this email address. To add a password please log in using your existing credentials."
}
```

##### Success

```
Response code : 201
{
    success: true,
    message: "User created. Email sent to user for confirmation"
}
```

If the user has already set up an account on BiT using the exactly same username and password then the response can be as follows. Error responses are identical for the user log in process.

```
Response code : 200
{
   success: true,
   message: "User is now logged in",
   user: { the user object },
   token: a string token to use in auth headers,
   roles: [roles set up for this user]
}
```