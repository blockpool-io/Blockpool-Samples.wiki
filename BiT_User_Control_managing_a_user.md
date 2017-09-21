Within this page are all the end points you need to manage the user like changing password, applying roles etc.

### Change password [SECURED](BiT_Generic_Authentication)

- you cannot reuse the same password

#### Request

```
PUT -> /usercontrol/password
{
   oldPassword: "the old password",
   newPassword: "the new password"
}
```

#### Response

The following responses are valid:

##### Error states

```
Response code : 500
{
    success: false,
    message: "Something went wrong changing your password",
    stack: { an error stack }
}
```
```
Response code : 400
{
    success: false,
    message: "You cannot re-use the same password",
    stack: null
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
    message: "Your password has been successfully changed"
}
```

Currently Roles are limited to hard coded within the system. Eventually we may allow clients to create new roles but not now.

- BiTLocations.brand : allows a user to act as a brand on Bit Locations
- BiTLocations.user : allows a user to act as a user on BiT Locations


### Add Role [SECURED](BiT_Generic_Authentication)

#### Request

```
POST -> /usercontrol/roles
{
   role: "a valid role"
}
```

#### Response

The following responses are valid:

##### Error states

```
Response code : 500
{
    success: false,
    message: "Failed to add role for user",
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
    message: "User role added",
    roles: [
        "all", "current", "roles", "including", "new", "one"
    ]
}
```

### Check Role [SECURED](BiT_Generic_Authentication)

#### Request

```
GET -> /usercontrol/roles/{{ a valid role }}
```

#### Response

The following responses are valid:

##### Error states

```
Response code : 500
{
    success: false,
    message: "failed while checking role",
    stack: { an error stack }
}
```
```
Response code : 401
{
    success: false,
    message: "does not have role",
    stack: null
}
```
##### Success
```
Response code : 200
{
    success: true,
    message: "has role"
}
```

### Get all roles [SECURED](BiT_Generic_Authentication)

#### Request

```
GET -> /usercontrol/roles
```

#### Response

The following responses are valid:

##### Error states

```
Response code : 500
{
    success: false,
    message: "failed while checking roles",
    stack: { an error stack }
}
```
```
Response code : 404
{
    success: false,
    message: "this user does not exist,
    stack: null
}
```
##### Success
```
Response code : 200
{
    success: true,
    roles: [
        "a role",
        "another role"
    ]
}
```

### Delete role [SECURED](BiT_Generic_Authentication)

#### Request

```
DELETE -> /usercontrol/roles/{{ a valid role name }}
```

#### Response

The following responses are valid:

##### Error states

```
Response code : 500
{
    success: false,
    message: "Failed to remove role for user",
    stack: { an error stack }
}
```
```
Response code : 404
{
    success: false,
    message: "this user does not exist,
    stack: null
}
```
##### Success
```
Response code : 200
{
    success: true,
    message: "User role removed"
}
```

### Delete user [SECURED](BiT_Generic_Authentication)

This is only ever a soft request.

- New user requests for the same username will be rejected
- in the future we may allow undelete

#### Request

```
DELETE -> /usercontrol/
```

#### Response

The following responses are valid:

##### Error states

```
Response code : 500
{
    success: false,
    message: "Failed to delete user",
    stack: { an error stack }
}
```
##### Success
```
Response code : 200
{
    success: true,
    message: "User deleted"
}
```