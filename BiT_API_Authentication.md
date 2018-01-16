# API Key Secured

All API secured endpoints require the following header field to be set:

- apiKey : the valid api key for the service you are attempting to use.

APIKeys are maintained via log in to myBlockpool and you will need to contact Blockpool to enable APIs for your user.

### Error Response Codes

#### 401

- api key missing from header
- invalid api key
- invalid api key - no matching user api
- invalid api key - role does not match for api key

(The following mean that your apikey is not set up correctly in myBlockpool API Admin area)

- invalid api key - apikey missing required metadata 'successfulRegistrationCallbackUrl'
- invalid api key - apikey missing required metadata 'successfulFederatedLoginCallbackUrl'
- invalid api key - apikey missing required metadata 'failedFederatedLoginCallbackUrl'

### Error Response Object

```
{
   success: false,
   message: 'message'
}
```