The purpose of this Example is to tie together the BiT User Control and BiT Wallet plugins to allow you to test the secure endpoints of BiT Wallet.

You need a token to access the secure endpoints. These tokens last 1 hour only and do NOT refresh.

I'll maybe add POSTMAN screenshots when I have them hosted somewhere but for now text will have to do you.

First of all you need to register. You can follow the API here : [Setting up a new user](BiT_User_Control_new_user). You will need to use real email addresses as the pin is actually really emailed out.

Once you have successfully registered and activated an account you need to log in and grab the token from the response. You can follow the API here: [Authentication end points](BiT_User_Control_authentication_end_points).

Once you have logged in you can use all the secure end points described here: [Secured BiT Wallet](BiT_Generic_Authentication). Another link to help, describing how to send the credentials, is found at [BiT Generic Authentication](BiT_Generic_Authentication)