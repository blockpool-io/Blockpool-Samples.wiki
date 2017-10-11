As a semi-financial organisation we take security very seriously. Certain actions require 2 factor authentication to be completed before they can be carried out.

For this purpose, for those endpoints secured with a One Time Key, you will need to request a one time key to be generated. This will cause an email to be sent to the user registered email. The email will contain two numbers and an operand.

For example:

*number one*: 5

*number two*: 3

*operand*: multiply

You will need to provide the result of the basic mathematical equation there in the request that is secured by one time key, along with the keyId returned when you request the key.

### One Time Key Snippet

```
oneTimeKey : {
  keyId: keyId from your request,
  result: user input
}
```

The numbers are always between one and one hundred, and the four operands are:

- add
- subtract
- multiply
- combine

The key has a very short expiry time (currently set to two minutes)