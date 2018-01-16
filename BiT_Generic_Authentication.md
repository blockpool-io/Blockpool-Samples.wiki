# Generic Authentication

All secured endpoints require the following header fields to be set:

- authtoken : this is the token provided on log in via _BiT User Control_
- authuser :  this is the username used to authenticate via _BiT User Control_

As this is a generic process that ALL secured endpoints go through there is no specific success; if you provide the correct authentication information then your request will continue past this gate and you will receive the response for the relevant request, as per the other documents.

### Error Response Codes

#### 401

- auth token missing from header
- invalid access token

### Error Response Object

```
{
   success: false,
   message: 'message'
}
```