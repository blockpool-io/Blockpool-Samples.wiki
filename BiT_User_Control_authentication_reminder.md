## Reminding a user of their authentication methods

With there being more than just password authentication available via BiT User Control we do not only provide a "forgotten password" process, and indeed do not suggest that the "forgotten password" process be offered to a user openly. Instead go through the "remind me of my authentication" process.

When you PUT to this end point you will always wait at least four seconds for a response, to prevent phishing of email addresses via this method. You will always receive a success result. An email is sent to the email address (if one is found in the system) and an example of this email is shown below.

### Request

```
PUT -> /usercontrol/remind

{
  "email": "email to remind for",
  "yourReference": "the name of your site which you want to appear in the email"
}
```

### Response

```
Response Code : 200

{
  "success": true,
  "message": "An email has possibly been sent"
}
```

### Example email

```
Some one has just requested a reminder email from myBlockpool using this email address.

If this was not requested by you then please do not worry; we have not given any indication that this email is associated with the website.

The authentication methods you have set up are as follows:

- Password Authentication

If you have forgotten your password please click here to carry out our forgotten password process.
```