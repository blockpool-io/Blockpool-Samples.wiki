Below are unsecured utilities available to all via BiT.

### Get current BPL Supply

#### Request

```
GET -> /wallet/utilities/bpl/supply
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
  success: false,
  message: "Something went wrong",
  stack: { an error stack }
}
```

##### Success

```
{
  "success": true,
  "supply": 'the current supply of BPL'
}
```