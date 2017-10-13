Within this page are all the requests related to authentication with BiT User Control.


### Log in

#### Request

```
PUT -> /usercontrol/login
POST -> /usercontrol/login

{
	"email": "user email address",
	"password": "a password"
}

```

#### Response

The following responses are valid:

##### Error states

```
Response code : 500
{
    success: false,
    message: "Failed to login user",
    stack: { an error stack }
}
```
```
Response code : 404
{
    success: false,
    message: "Invalid credentials",
    stack: null
}
```
```
Response code : 400
{
    success: false,
    message: "Missing required fields",
    stack: null
}
```
##### Success
```
Response code : 200
{
    success: true,
    message: "User is now logged in",
    token: "the token to use in future requests",
    roles: [
        "role", "for", "user"
    ]
}
```
If a log in is successful then you will recieve the token back. This should be passed in the header for all authenticated requests to the BiT. ([Click here for information on authentication](BiT_Generic_Authentication))

We have also exposed an endpoint to allow you to authenticate within your own app via a call to the BiT.

### Log out

#### Request
```
PUT -> /usercontrol/logout

{
	"username": "uniqueNameForThisAccount"
}
```

#### Response

There is no response defined. In the future may send a summary of activity during this user session.

### Validate token

#### Request

```
GET -> /usercontrol/validateToken/{{ the token returned on log in }}
```

#### Response

The following responses are valid:

##### Error states

```
Response code : 401
{
    success: false,
    message: "Failed to validate token",
    stack: { an error stack }
}
```
##### Success
```
Response code : 200
{
    success: true,
    message: "User is now logged in",
    token: "the token to use in future requests"
}
```