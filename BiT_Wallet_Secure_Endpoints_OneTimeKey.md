Within the wallet there are certain actions which require a one time key entry.

## Activities

- sendfunds

## Request

```
GET -> /:currency/onetimekey/:activity

```

## Responses

### Error states

The following are acceptable responses

```
Response code 500
{
  success: false,
  message: "Invalid request",
  stack: an error stack
}
```

### Success states

```
Response code 201
{
  success: true,
  keyId: your reference to the one time key
}
```