In the case that you use BiT User Control to authenticate for your site and you want to allow your users to sign up for the Integrator Campaign, just authenticate them as usual and then, while they are authenticated, call the following API (with the correct Campaign API Key in the apikey header).

## Request

```
PUT -> /bitintegrator

```

## Responses

The following are expected responses:

### Error state

```
Response code 400
{
  success: false,
  message: "missing required foreign key information"
}
```

### Success state

```
Response code 201
{
  ourkey: "the key we have created"
  location: "the location for sign up via my.blockpool.io"
}
```

You have the option of integrating BiT User Control at this point and if you do so you should follow [these instructions](BiT_User_Control_Signing_Up_A_New_User_To_A_Campaign) for the additional parameters you'll need to pass to tie it all together.

Alternatively just provide the location as a hyperlink and allow users to go ahead and register themselves.