## Geo Velocity API

#### MIME Type
`
application/json
`
#### Request Type
`
POST
`

#### Request Parameters

| Name           | Example                              | Type | Required | Data Type |
|----------------|--------------------------------------|------|----------|-----------|
| username       | jim                                  | Form | yes      | string    |
| unix_timestamp | 1586477927                           | Form | yes      | number    |
| event_uuid     | 85ad929a-db03-4bf4-9541-8f728fa12e98 | Form | yes      | string    |
| ip_address     | 65.49.22.66                          | Form | yes      | striing   |


#### Example Request:

```
$ curl -X POST -d '{"username": "jim",
"unix_timestamp": 1586477927,
"event_uuid": "85ad929a-db03-4bf4-9541-8f728fa12e98", "ip_address": "65.49.22.66"}' http://localhost:8080/v1/geovelocity
```

#### Example Response:


Status: <span style="color:green">200 ok</span>

```
{
  "currentGeo": {
    "lat": 33.491,
    "lon": -112.2491,
    "radius": 10
  },
  "precedingIpAccess": {
    "ip": "35.208.83.97",
    "lat": 37.751,
    "lon": -97.822,
    "radius": 1000,
    "speed": 79,
    "timestamp": 1586438757
  },
  "subsequentIpAccess": {
    "ip": "78.31.205.251",
    "lat": 40.7308,
    "lon": -73.9975,
    "radius": 1000,
    "speed": 163,
    "timestamp": 1586525157
  },
  "travelFromCurrentGeoSuspicious": false,
  "travelToCurrentGeoSuspicious": false
}
```

Status: <span style="color:red">400 Bad Request</span>


This error is farily clear, its when a UniqueID exists and someone trys to use it again.
```
{
  "message": "Error, UUID Exists",
  "status": "400"
}
```
This happens because a specific user has the submitted unix timestamp already.
```
{
  "message": "Error, User event already exists with that timestamp",
  "status": "400"
}
```
This happens when you are sending bad json.
```
{
  "message": "Error, Malformed Request",
  "status": "400"
}
```

Status: <span style="color:red">500 Internal Server Error</span>

This happens because you are missing the mime type application/json in your Content-Type header.
```
{
  "message": "Error, your request should be adjusted to add Content-Type header with mime application/json",
  "status": "500"
}
```
This is just bad stuff happening on our side that one of our devs messed up.  Forgive them they are great people... seriously.
```
{
  "message": "Error, Something went wrong with your request, please contact your administrator.",
  "status": "500"
}
```



