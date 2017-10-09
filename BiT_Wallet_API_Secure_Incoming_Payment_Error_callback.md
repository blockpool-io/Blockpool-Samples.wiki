In the case that an expected payment enters an error state we will POST back to the _errorCallbackUrl_ provided when the payment expectation was set and return a standard error object as the body.

Example messages are:

"Received x and expected y"