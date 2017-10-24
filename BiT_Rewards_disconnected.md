In the case that you do not make use of BiT User Control for your authorisation then do not worry, it is very simple to integrate BiT Rewards despite this.

# Provide a "sign up" link on your site

Each individual who is going to be able to earn from your campaign will need to sign up for BiT and associate the social media accounts they will be using in the campaigns. We make this very easy by providing you with a url for the users to click which will make the sign up process totally seamless. Eventually we aim to provide packaged UI to inflate into a div on your site.

## Request

First of all provide us with something unique you know about this user. It could be your own user identity key or an email address; we will only use it for this limited sign up process and will remove it completely once the sign up process is complete, or after a certain amount of time. You will also be able to manage the information we store about your users via your BiT Rewards dashboard.

In the case that the clientForeignKey has been used before you will receive the same "ourkey" id each time.

```
POST -> /bitrewards

{
   clientForeignKey: "something unique you know about the user"
}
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
  success: true,
  ourkey: "the key we have created"
  initiatingLocation: "the location for sign up via my.blockpool.io which does NOT trigger any rewards",
  activatingLocation: "the location for sign up via my.blockpool.io which DOES trigger any rewards"
}
```

You have the option of integrating BiT User Control at this point and if you do so you should follow [these instructions](BiT_User_Control_Signing_Up_A_New_User_To_A_Campaign) for the additional parameters you'll need to pass to tie it all together.

Alternatively just provide the location as a hyperlink and allow users to go ahead and register themselves.

If you wish you can append the user email that you are aware of to the end of the uri provided in the _location_ then add it as follows to the link:

```
?usermail={ email }
```

### Activating the user

If your user clicks the link _initiatingLocation_ they will not receive any seed rewards, nor will they be able to take advantage of any further rewards you may have set up on your campaign.

If you then want to enable seed rewards / other rewards you will need to call the following endpoint, making use of _ourkey_ returned above.

```
PUT -> /bitrewards/activate

{
  referrerId: ourKey,
  clientForeignKey: the same key as provided on initiate for this client
}
```

This will enable the rewards API for the user referred to by that key.