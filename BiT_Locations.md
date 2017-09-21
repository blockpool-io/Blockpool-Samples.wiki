# BiT Locations

BiT Locations allows you to generate rewards for registered users based on location and time based data.

## Contract 

*ALL* of these end points are secured and require the following header fields to be set:

- authtoken : this is the token provided on log in via _BiT User Control_
- authuser :  this is the username used to authenticate via _BiT User Control_

### Get all reward locations saved by a Brand User

#### Request

```
GET -> /bitlocation/locations/brand
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
    success: false,
    message: "something went wrong getting reward locations",
    stack: { an error stack }
}
```

##### Success

```
Response code 200
{
    success: true,
    journeys: [
      {
        brand: "brand name",
        name: "location name",
        location: {
          type: "Point",
          coordinates: [
            longitude,
            latitude
          ]
        },
        latitude: latitude (number),
        longitude: longitude (number),
        proximity: proximity (number),
        simple: true/false,
        simpleProximityAmount: amount (number),
        timeBased: true/false,
        timeBasedProximityAmount: amount (number),
        timeBasedProximityTime: time in minutes (number),
        disabled: true/false,
        deleted: true/false,
        rewards: [
            { the reward object }
        ],
        totalAmount: total coins paid out on this location (number),
        associations: [
            username, of, people, earning, here
      }
    ]
}
```

### Get all reward locations relevant for a user

**this excludes any locations created by this user for their own brand**

#### Request

```
GET -> /bitlocation/locations/user
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
    success: false,
    message: "something went wrong getting reward locations",
    stack: { an error stack }
}
```

##### Success

```
Response code 200
{
    success: true,
    journeys: [
      {
        brand: "brand name",
        name: "location name",
        location: {
          type: "Point",
          coordinates: [
            longitude,
            latitude
          ]
        },
        latitude: latitude (number),
        longitude: longitude (number),
        proximity: proximity (number),
        simple: true/false,
        simpleProximityAmount: amount (number),
        timeBased: true/false,
        timeBasedProximityAmount: amount (number),
        timeBasedProximityTime: time in minutes (number),
        disabled: true/false,
        deleted: true/false,
        isAssociated: true/false (is this user earning from this location)
      }
    ]
}
```

### Add new reward location

#### Request

```
POST -> /bitlocation/locations
{
        brand: "brand name",
        name: "location name",
        latitude: latitude (number),
        longitude: longitude (number),
        proximity: proximity (number),
        simple: true/false,
        simpleProximityAmount: amount (number),
        timeBased: true/false,
        timeBasedProximityAmount: amount (number),
        timeBasedProximityTime: time in minutes (number),
        disabled: true/false,
        deleted: true/false
      }
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
    success: false,
    message: "Unable to save new location",
    stack: { an error stack }
}
```

##### Success

```
Response code 201
{
    success: false,
    message: "new location saved",
    locations: [ { array of location objects with associations included } ]
}
```

### Record a user as earning on a location

#### Request

```
PUT-> /bitlocation/locations/registerEarnerFor/{{ locationId }}
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
    success: false,
    message: "Unable to associate user with location",
    stack: { an error stack }
}
```

##### Success

```
Response code 201
{
    success: false,
    message: "User registered to earn"
}
```


### Record a user movement

#### Request

```
POST-> /bitlocation/journeys
{
	"movementBy": "uniqueUserName",
	"lat": "51.49506473014368",
	"long": "-0.10833978652954102",
	"when": "23 Aug 2017 13:15:12"
}
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
    success: false,
    message: "something went wrong recording this movement",
    stack: { an error stack }
}
```
```
Response code 403
{
    success: false,
    message: "You must have a wallet to continue this request",
    stack: null
}
```

##### Success

```
Response code 201
{
    success: false,
    message: "Movement logged correctly"
}
```

### Get users that are currently associated with a brand

#### Request

```
GET-> /bitlocation/brands/users
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
    success: false,
    message: "something went wrong getting users associated with brand",
    stack: { an error stack }
}
```

##### Success

```
Response code 200
{
    success: false,
    usersForBrand: ["users", "earning", "from", "brand"]
}
```

### Query for movements for a list of users

#### Request

```
POST-> /bitlocation/journeys/users
{
    [
      {
        "username": "uniqueUserName"
      }
    ]
}
```

#### Response

The following responses are valid:

##### Error states

```
Response code 500
{
    success: false,
    message: "something went wrong getting journeys for users",
    stack: { an error stack }
}
```

##### Success

```
Response code 200
{
    success: false,
    users: [
        { 
          "username" : "uniqueUserName",
          "logs" : [ { user logs object } ], // WILL FILL IN LATER
          "rewards" : [ user rewards object ], // WILL FILL IN LATER
          "steps" : number of steps,
          "totalAmount" : total reward earned,
        }
    ]
}
```