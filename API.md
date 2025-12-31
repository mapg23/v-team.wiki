# API Documentation (v1)

## Overview

This REST API allows interaction with the e-scooter sharing platform.
It supports user authentication, bike rentals, city and station management, and payments.
All responses are in JSON format.

## System Flow Overview

The system follows a layered structure:

Frontend (web & mobile) sends requests to the API, the backend handles the logic and communicates with the database.

![API interactions](./assets/API-interaction.png)

- Users and administrators interact via the frontend.
- The backend handles authentication, business logic, and CRUD operations through RESTful endpoints.
- The database stores information about users, cities, stations, zones, bikes, payments, and rentals.
- Each bike runs a small program that reports its GPS position, battery level, and status to the backend at regular intervals.

## API Endpoints

![API overview](./assets/api-overview.png)

## Table of Contents

1. [Users](#users)

   - [POST /api/v1/users](#post-apiv1users)
   - [GET /api/v1/users](#get-apiv1users)
   - [GET /api/v1/users/{id}](#get-apiv1usersid)
   - [PUT /api/v1/users/{id}](#put-apiv1usersid)
   - [PATCH /api/v1/users/{id}](#patch-apiv1usersid)
   - [DELETE /api/v1/users/{id}](#delete-apiv1usersid)

2. [Cities](#cities)
   - [GET /api/v1/cities](#get-apiv1cities)
   - [GET /api/v1/cities/{id}](#get-apiv1citiesid)
   - [PUT /api/v1/cities/{id}](#put-apiv1citiesid)
   - [GET /api/v1/cities/{id}/bikes](#get-apiv1citiesidbikes)
   - [GET /api/v1/cities/{id}/stations](#get-apiv1citiesidstations)
   - [GET /api/v1/cities/{id}/parkings](#get-apiv1citiesidparkings)
   - [GET /api/v1/cities/{id}/bike/{bikeId}](#get-apiv1citiesidbikebikeid)
3. [Bikes](#bikes)
   - [GET /api/v1/bikes](#get-apiv1bikes)
   - [GET /api/v1/bikes/{id}](#get-apiv1bikesid)
   - [POST /api/v1/bikes](#post-apiv1bikes)
   - [PUT /api/v1/bikes/{id}](#put-apiv1bikesid)
   - [PUT /api/v1/bikes/{id}/move](#put-apiv1bikesidmove)
   - [DELETE /api/v1/bikes/{id}](#delete-apiv1bikesid)
4. [Stations](#stations)
   - [GET /api/v1/stations](#get-apiv1stations)
   - [GET /api/v1/stations/{id}](#get-apiv1stationsid)
   - [POST /api/v1/stations](#post-apiv1stations)
   - [PUT /api/v1/stations/{id}](#put-apiv1stationsid)
   - [DELETE /api/v1/stations/{id}](#delete-apiv1stationsid)
   - [GET /api/v1/stations/{id}/bikes](#get-apiv1stationsidbikes)
5. [Parkings](#parkings)
   - [GET /api/v1/parkings](#get-apiv1parkings)
   - [GET /api/v1/parkings/{id}](#get-apiv1parkingsid)
   - [POST /api/v1/parkings](#post-apiv1parkings)
   - [PUT /api/v1/parkings/{id}](#put-apiv1parkingsid)
   - [DELETE /api/v1/parkings/{id}](#delete-apiv1parkingsid)
   - [GET /api/v1/parkings/{id}/bikes](#get-apiv1parkingsidbikes)
6. [Auth](#auth)
   - [POST /api/v1/register](#post-apiv1register-1)
   - [POST /api/v1/login](#post-apiv1login-1)
   - [POST /api/v1/oauth/login](#post-apiv1oauthlogin)
   - [POST /api/v1/oauth/get_state](#post-apiv1oauthget_state)
7. [Stripe Payments](#stripe-payments)
   - [POST /api/v1/create-intent](#post-apiv1create-intent)
   - [POST /api/v1/payment-success](#post-apiv1payment-success)
   - [POST /api/v1/webhook](#post-apiv1webhook)
8. [Trips](#trips)
   - [POST /api/v1/trips](#post-apiv1trips)
   - [PUT /api/v1/trips/{id}](#put-apiv1tripsid)
   - [DELETE /api/v1/trips/{id}](#delete-apiv1tripsid)
   - [GET /api/v1/trips/user/{id}](#get-apiv1tripsuserid)
   - [GET /api/v1/trips/{id}](#get-apiv1tripsid)

### Users

This resource manages users in the system, including creating, reading, updating, and deleting user information.

#### POST /api/v1/users

Creates a new user in the system.

#### Request

```
{
    "username": "Anna Svensson",
    "email": "anna@example.com",
    "password": "xxxx"
}

```

#### Response

```
[
    {
        "id": 40,
        "username": "Anna Svensson",
        "email": "anna@example.com"
    }
]
```

#### HTTP Codes

```
201: user created successfully
400: validation error (missing fields or invalid email)
500: server error
```

#### GET /api/v1/users

Admin only – Get all users in the database.

#### Response

```
[
    {
        "id": 40,
        "username": "Anna Svensson",
        "email": "anna@example.com"
    },
    {
        "id": 41,
        "username": "Anders Ericsson",
        "email": "anders@example.com"
    }
]
```

#### HTTP Codes

```
200: list of users
400: invalid email format
500: server error
```

#### GET /api/v1/users/{id}

Get a user by ID.

Example:

GET /api/v1/users/40

#### Response

```
[
    {
        "id": 40,
        "username": "Anna Svensson",
        "email": "anna@example.com"
    }
]
```

#### HTTP Codes

```
200: user found
400: invalid user ID
500: server error
```

#### PUT /api/v1/users/{id}

Updates all information of a user by ID.

Example:

PUT /api/v1/users/40

#### Request

```

{
    "username": "Anna Holm",
    "password": "XXXX",
    "email": "anna.H@example.com"
}


```

#### Response

```
[
    {
        "id": 40,
        "username": "Anna Holm",
        "email": "anna.H@example.com"
    }
]
```

#### HTTP Codes

```
200: updated user
400: invalid user ID
500: server error
```

#### PATCH /api/v1/users/{id}

Updates part of a user’s information by ID.

Example:

PATCH /api/v1/users/40

#### Request

```
{
    "username": "Anna Holm",
    "password": "XXX000",
    "email": "anna.Holm@example.com"
}

```

#### Response

```
[
    {
        "id": 40,
        "username": "Anna Holm",
        "email": "anna.Holm@example.com"
    }
]
```

#### HTTP Codes

```
200: updated user
400: invalid user ID
500: server error
```

#### DELETE /api/v1/users/{id}

Deletes a user by ID.

Example:

DELETE /api/v1/users/40

#### Response

```
status 204 No Content
```

#### HTTP Codes

```
204: user deleted successfully
400: invalid user ID
500: server error
```

### Cities

This resource manages cities in the system, including creating, reading, updating, and deleting city information.

#### POST /api/v1/cities

Admin only – Creates a new city.

#### Request

```
{
    "name": "Uppsala"
}
```

#### Response

```
[
    {
        "id": 4,
        "name": "Uppsala",
        "latitude": "59.858613",
        "longitude": "17.638744"
    }
]
```

#### HTTP Codes

```
201: city created successfully
400: name is missing
404: city not found via geocoding
409: city already exists
500: server error
```

#### GET /api/v1/cities

Get a list of all cities.

#### Response

```
[
    {
        "id": 1,
        "name": "Bankeryd",
        "latitude": "57.860210",
        "longitude": "14.124000"
    },
    {
        "id": 2,
        "name": "Habo",
        "latitude": "57.906700",
        "longitude": "14.076740"
    },
    {
        "id": 3,
        "name": "Jönköping",
        "latitude": "57.781400",
        "longitude": "14.156200"
    }
]

```

#### HTTP Codes

```
200: list of cities or single city
500: server error
```

#### GET /api/v1/cities/{id}

Get a specific city by ID.

Example:

GET /api/v1/cities/1

#### Response

```
[
    {
    "id": 1,
    "name": "Bankeryd",
    "latitude": "14.130500",
    "longitude": "57.860000",
    "bikeCount": 333,
    "stationCount": 5,
    "parkingCount": 10
    }
]
```

#### HTTP Codes

```
200: city details
400: invalid city ID
404: city not found
500: server error
```

#### DELETE /api/v1/cities/{id}

Admin only – Deletes a city by ID.

Example:

DELETE /api/v1/cities/4

#### Response

```
status 204 No Content
```

#### HTTP Codes

```
204: city deleted successfully
400: invalid city ID
500: server error
```

### Bikes in a City

#### GET /api/v1/cities/{id}/bikes

Get all bikes in a city.

Example:

GET /api/v1/cities/3/bikes

#### Response

```
[
    {
        "id": 1,
        "status": 10,
        "battery": 80,
        "latitude": "57.783100",
        "longitude": "14.166800",
        "occupied": 0,
        "city_id": 3,
        "current_zone_type": null,
        "current_zone_id": null
    },
    {
        "id": 2,
        "status": 10,
        "battery": 50,
        "latitude": "57.782100",
        "longitude": "14.164900",
        "occupied": 0,
        "city_id": 3,
        "current_zone_type": "charging",
        "current_zone_id": 1
    },
    {
        "id": 3,
        "status": 10,
        "battery": 70,
        "latitude": "57.783100",
        "longitude": "14.166800",
        "occupied": 0,
        "city_id": 3,
        "current_zone_type": "parking",
        "current_zone_id": 2
    }
]
```

#### HTTP Codes

```
200: list of bikes
404: city not found
500: server error
```

#### GET /api/v1/cities/{id}/stations

Get all stations in a city.

Example:

GET /api/v1/cities/3/stations

#### Response

```
[
    {
        "id": 1,
        "city_id": 3,
        "name": "Central Station",
        "latitude": "57.783100",
        "longitude": "14.166800",
        "capacity": 50
    },
    {
        "id": 2,
        "city_id": 3,
        "name": "North Station",
        "latitude": "57.784200",
        "longitude": "14.167900",
        "capacity": 20
    }
]
```

#### HTTP Codes

```
200: list of stations
400: invalid city ID
404: city not found
500: server error
```

#### GET /api/v1/cities/{id}/parkings

Get all parking zones in a specific city.

Example:

GET /api/v1/cities/3/parkings

#### Response

```
[
    {
        "id": 1,
        "city_id": 3,
        "max_lat": "57.784000",
        "max_long": "14.168000",
        "min_lat": "57.782000",
        "min_long": "14.166000"
    },
    {
        "id": 2,
        "city_id": 3,
        "max_lat": "57.785500",
        "max_long": "14.170000",
        "min_lat": "57.783500",
        "min_long": "14.167500"
    }
]
```

#### HTTP Codes

```
200: list of parking zones
400: invalid city ID
404: city not found
500: server error
```

#### GET /api/v1/cities/{id}/bike/{bikeId}

Get a specific bike in a specific city.

Example:

GET /api/v1/cities/1/bike/2

#### Response

```
{
    "id": 2,
    "status": 10,
    "battery": 76,
    "latitude": "57.862900",
    "longitude": "14.127100",
    "occupied": 0,
    "city_id": 1,
    "current_zone_type": null,
    "current_zone_id": null
}
```

#### HTTP Codes

```
200: bike found
404: city or bike not found
500: server error
```

### Bikes

This resource manages bikes in the system, including creating, reading, updating, and deleting bike information.

#### POST /api/v1/bikes

Admin only – Creates a new bike.

#### Request

```
{
    "status": 10,
    "battery": 100,
    "latitude": 57.857000,
    "longitude": 14.178000,
    "occupied": 0,
    "cityId": 2,
    "currentZoneType": "charging",
    "currentZoneId": 2
}

The fields currentZoneType and currentZoneId are optional. They are null when no zone type or zone ID is provided. In this case, it is considered free parking.

```

#### Response

```
{
    "id": 11,
    "status": 10,
    "battery": 100,
    "latitude": "57.857000",
    "longitude": "14.178000",
    "occupied": 0,
    "city_id": 2,
    "current_zone_type": "charging",
    "current_zone_id": 2
}
```

#### HTTP Codes

```
201: bike created successfully
400: missing or invalid fields
500: server error
```

#### GET /api/v1/bikes

Gets all bikes.

#### Response

```
[
    {
        "id": 1,
        "status": 10,
        "battery": 88,
        "latitude": "57.863800",
        "longitude": "14.128300",
        "occupied": 0,
        "city_id": 1,
        "current_zone_type": null,
        "current_zone_id": null
    },
    {
        "id": 3,
        "status": 10,
        "battery": 92,
        "latitude": "57.916500",
        "longitude": "14.053400",
        "occupied": 0,
        "city_id": 2,
        "current_zone_type": "parking",
        "current_zone_id": 2
    },
    {
        "id": 5,
        "status": 10,
        "battery": 55,
        "latitude": "57.783100",
        "longitude": "14.166800",
        "occupied": 0,
        "city_id": 3,
        "current_zone_type": "charging",
        "current_zone_id": 1
    }
]
```

#### HTTP Codes

```
200: list of bikes
500: server error
```

#### GET /api/v1/bikes/{id}

Gets a bike by its ID.

Example:

GET /api/v1/bikes/1

#### Response

```
{
    "id": 1,
    "status": 10,
    "battery": 88,
    "latitude": "57.863800",
    "longitude": "14.128300",
    "occupied": 0,
    "city_id": 1,
    "current_zone_type": null,
    "current_zone_id": null
}
```

#### HTTP Codes

```
200: bike found
400: invalid bike ID
404: bike not found
500: server error
```

#### PUT /api/v1/bikes/{id}

Updates a bike by ID.

Example:

PUT /api/v1/bikes/1

#### Request

```
{
    "status": 10,
    "battery": 100,
    "latitude": "57.863800",
    "longitude": "14.128300",
    "occupied": 0,
    "cityId": 1,
    "currentZoneType": "charging",
    "currentZoneId": 2
}
```

#### Response

```
{
    "id": 1,
    "status": 10,
    "battery": 100,
    "latitude": "57.863800",
    "longitude": "14.128300",
    "occupied": 0,
    "city_id": 1,
    "current_zone_type": "charging",
    "current_zone_id": 2
}
```

#### HTTP Codes

```
200: bike updated successfully
400: invalid bike ID or invalid zone
404: bike not found
500: server error
```

#### DELETE /api/v1/bikes/{id}

Deletes a bike by ID.

Example:

DELETE /api/v1/bikes/5

#### Response

```

status 204 No Content

```

#### HTTP Codes

```

204: bike deleted successfully
400: invalid bike ID
404: bike not found
500: server error

```

#### PUT /api/v1/bikes/{id}/move

Moves a bike to a different zone.

Example:

PUT /api/v1/bikes/1/move

#### Request

```

{
    "zoneType": "charging",
    "zoneId": 1
}

```

#### Response

```
{
    "bike": {
        "id": 1,
        "status": 10,
        "battery": 88,
        "latitude": "57.863500",
        "longitude": "14.129200",
        "occupied": 0,
        "city_id": 1,
        "current_zone_type": "charging",
        "current_zone_id": 1
    },
    "simulator": "ok"
}

```

simulator can be "ok" if the update succeeded, or "failed" if the simulator could not be updated.

#### HTTP Codes

```
200: bike moved successfully
400: invalid zone type, zone ID, or coordinates
404: bike not found
500: server error
```

### Stations

This resource handles all station-related operations such as creating, listing, updating, and deleting stations.

#### POST /api/v1/stations

Admin only – Creates a new station.

Example:

POST /api/v1/stations

#### Request

```

{
    "cityId": 2,
    "name": "Central Station",
    "latitude": 57.916800,
    "longitude": 14.053100,
    "capacity": 15
}

```

#### Response

```

{
    "id": 6,
    "cityId": 2,
    "name": "Central Station",
    "latitude": 57.916800,
    "longitude": 14.053100,
    "capacity": 15
}

```

#### HTTP Codes

```
201: station created successfully
400: missing required fields or invalid data
404: city or station not found
500: server error
```

#### GET /api/v1/stations

Gets all stations in the system. Optionally filter by city using `?cityId=`.

Example:

GET /api/v1/stations
GET /api/v1/stations?cityId=3

#### Response

```
[
    {
        "id": 1,
        "cityId": 1,
        "name": "Central Station",
        "latitude": 57.8638,
        "longitude": 14.1283,
        "capacity": 100
    },
    {
        "id": 2,
        "cityId": 2,
        "name": "Central point",
        "latitude": 57.9168,
        "longitude": 14.0531,
        "capacity": 70
    },
    {
        "id": 3,
        "cityId": 3,
        "name": "North Station",
        "latitude": 57.7831,
        "longitude": 14.1668,
        "capacity": 30
    }
]
```

#### HTTP Codes

```
200: list of stations
500: server error
```

#### GET /api/v1/stations/{id}

Get a specific station by its ID.

Example:

GET /api/v1/stations/5

#### Response

```
{
    "id": 5,
    "cityId": 1,
    "name": "Central station",
    "latitude": 57.8635,
    "longitude": 14.1292,
    "capacity": 100
}
```

#### HTTP Codes

```
200: station found
400: invalid station ID
404: station not found
500: server error
```

#### PUT /api/v1/stations/{id}

Admin only – Updates a station by its ID.

Example:

PUT /api/v1/stations/5

#### Request

```
{
    "cityId": 2,
    "name": "Central Station Updated",
    "latitude": 57.783500,
    "longitude": 14.167000,
    "capacity": 20
}
```

#### Response

```
{
    "id": 5,
    "cityId": 2,
    "name": "Central Station Updated",
    "latitude": 57.7835,
    "longitude": 14.167,
    "capacity": 20
}
```

#### HTTP Codes

```
200: station updated successfully
400: invalid station ID
404: station not found
500: server error
```

#### DELETE /api/v1/stations/{id}

Admin only – Deletes a station by its ID.

Example:

DELETE /api/v1/stations/5

#### Response

```
status 204 No Content
```

#### HTTP Codes

```
204: station deleted successfully
400: invalid station ID
404: station not found
500: server error
```

#### GET /api/v1/stations/{id}/bikes

Gets all bikes in a specific station, including the total count and detailed information for each bike.

Example:

GET /api/v1/stations/2/bikes

#### Response

```
{
    "stationId": 2,
    "bikeCount": 3,
    "bikes": [
        {
            "id": 4,
            "status": 10,
            "battery": 65,
            "latitude": "57.916800",
            "longitude": "14.053100",
            "occupied": 0,
            "city_id": 2,
            "current_zone_type": "charging",
            "current_zone_id": 2
        },
        {
            "id": 7,
            "status": 10,
            "battery": 90,
            "latitude": "57.857000",
            "longitude": "14.178000",
            "occupied": 0,
            "city_id": 2,
            "current_zone_type": "charging",
            "current_zone_id": 2
        },
        {
            "id": 8,
            "status": 10,
            "battery": 50,
            "latitude": "57.857000",
            "longitude": "14.178000",
            "occupied": 0,
            "city_id": 2,
            "current_zone_type": "charging",
            "current_zone_id": 2
        }
    ]
}
```

#### HTTP Codes

```
200: list of bikes
400: invalid station ID
404: station not found
500: server error
```

### Parkings

This resource manages parking zones within cities, including creating, listing, updating, and deleting parking areas.

#### POST /api/v1/parkings

Admin only – Creates a new parking zone.

#### Request

```
{
    "cityId": 3,
    "maxLat": 57.785000,
    "maxLong": 14.167000,
    "minLat": 57.783000,
    "minLong": 14.165000
}
```

#### Response

```
{
    "id": 4,
    "cityId": 3,
    "maxLat": 57.785,
    "maxLong": 14.167,
    "minLat": 57.783,
    "minLong": 14.165
}
```

#### HTTP Codes

```
201: parking zone created successfully
400: missing required fields
404: parking zone not found
500: server error
```

### GET /api/v1/parkings

Gets all parking zones.

#### Request

```
GET /api/v1/parkings
```

#### Response

```
[
    {
        "id": 1,
        "cityId": 1,
        "maxLat": 57.865,
        "maxLong": 14.1305,
        "minLat": 57.86,
        "minLong": 14.125
    },
    {
        "id": 2,
        "cityId": 2,
        "maxLat": 57.918,
        "maxLong": 14.055,
        "minLat": 57.914,
        "minLong": 14.05
    },
    {
        "id": 3,
        "cityId": 3,
        "maxLat": 57.784,
        "maxLong": 14.168,
        "minLat": 57.781,
        "minLong": 14.162
    }
]
```

#### HTTP Codes

```
200: list of parking zones
500: server error
```

### GET /api/v1/parkings/{id}

Gets a specific parking zone by its ID.

#### Request

```
GET /api/v1/parkings/2
```

#### Response

```
{
    "id": 2,
    "cityId": 2,
    "maxLat": 57.918,
    "maxLong": 14.055,
    "minLat": 57.914,
    "minLong": 14.05
}
```

#### HTTP Codes

```
200: parking zone found
400: invalid parking ID
404: parking zone not found
500: server error
```

### PUT /api/v1/parkings/{id}

Updates a parking zone by its ID.

#### Request

```
PUT /api/v1/parkings/2
```

```
{
    "cityId": 2,
    "maxLat": 57.917,
    "maxLong": 14.054,
    "minLat": 57.915,
    "minLong": 14.052
}
```

#### Response

```
{
    "id": 2,
    "cityId": 2,
    "maxLat": 57.917,
    "maxLong": 14.054,
    "minLat": 57.915,
    "minLong": 14.052
}
```

#### HTTP Codes

```
200: parking zone updated successfully
400: invalid parking ID
404: parking zone not found
500: server error
```

### DELETE /api/v1/parkings/{id}

Deletes a parking zone by its ID.

#### Example

```
DELETE /api/v1/parkings/2
```

#### Response

```
status 204 No Content
```

#### HTTP Codes

```
204: parking zone deleted successfully
400: invalid parking ID
404: parking zone not found
500: server error
```

### GET /api/v1/parkings/{id}/bikes

Gets all bikes in a specific parking zone.

#### Example

```
GET /api/v1/parkings/1/bikes
```

#### Response

```
{
    "parkingId": 1,
    "bikeCount": 1,
    "bikes": [
        {
            "id": 10,
            "status": 10,
            "battery": 70,
            "latitude": "57.782500",
            "longitude": "14.166000",
            "occupied": 0,
            "city_id": 1,
            "current_zone_type": "parking",
            "current_zone_id": 1
        }
    ]
}
```

#### HTTP Codes

```
200: list of bikes
400: invalid parking ID
404: parking zone not found
500: server error
```

### Auth

This resource handles authentication and authorization for users. It provides endpoints for registering new users, logging in via email/password, OAuth login, and generating encrypted states for OAuth flows. It issues JWTs for authenticated sessions and ensures input validation for security.

### POST /api/v1/register

Registers a new user in the system.

#### Request

```
{
    "email": "anna@example.com",
    "password": "xxxx",
    "username": "Anna Svensson"
}
```

#### Response

```
{
    "id": 40,
    "email": "anna@example.com",
    "username": "Anna Svensson"
}
```

#### HTTP Codes

```
200: user registered successfully
400: validation error (invalid fields or user already exists)
500: server error
```

### POST /api/v1/login

Logs in a user using email/password credentials. Returns a JWT if successful.

#### Request

```
{
    "email": "anna@example.com",
    "password": "xxxx",
    "username": "Anna Svensson"
}
```

#### Response

```
{
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### HTTP Codes

```
200: login successful
401: invalid credentials
500: server error
```

### POST /api/v1/oauth/login

Logs in or registers a user via OAuth provider and returns a JWT.

#### Request

```
{
    "rawState": "...",
    "encryptedState": "...",
    "code": "...",
    "code_verifier": "..."
}
```

#### Response

```
{
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### HTTP Codes

```
200: login successful
401: invalid OAuth credentials
500: server error
```

---

### POST /api/v1/oauth/get_state

Generates an encrypted OAuth state value for security.

#### Request

```
{
    "state": "some-random-value"
}
```

#### Response

```
{
    "encryptedState": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### HTTP Codes

```
200: encrypted state generated
400: invalid input
500: server error
```

### Payments

This resource manages user payments through Stripe, including creating payment intents and updating user wallet balances after successful payments.

#### POST /api/v1/create-intent

Creates a Stripe payment intent.

#### Request

```
{
    "amount": 5000  // Amount in öre (e.g., 5000 = 50 SEK)
}
```

#### Response

```
{
    "clientSecret": "pi_1Hxxxx_secret_xxxxx"
}
```

#### HTTP Codes

```
200: client secret returned
500: server error
```

#### POST /api/v1/payment-success

Updates user wallet balance after a successful payment.

#### Request

```
{
    "userId": 3,
    "intentId": "pi_1Hxxxx",
    "status": "succeeded"
}
```

#### Response

```
{
    "added": 50,    // Amount added in SEK
    "balance": 120  // New wallet balance in SEK
}
```

#### HTTP Codes

```
200: payment processed successfully
500: server error
```

### Stripe Webhooks

These routes handles incoming Stripe webhook events, verifying their signatures and processing payment-related notifications.

#### POST /api/v1/webhook

Receives events from Stripe and verifies their signature. Handles events such as payment intent success and payment method attachment.

#### Request

```
Headers:
  stripe-signature: <signature from Stripe>
Body:
  Raw JSON payload sent by Stripe
```

#### Response

```
{
    "received": true
}
```

#### HTTP Codes

```
200: webhook received and verified
400: signature verification failed or invalid request
```

### Trips

This resource manages user trips. It allows starting, ending, fetching, and deleting trips, as well as retrieving all trips for a specific user.

#### POST /api/v1/trips

Starts a new trip.

Example:

POST /api/v1/trips

#### Request

```
{
  "userId": 1,
  "bikeId": 2
}
```

#### Response

```
[
  {
    "id": 5,
    "userId": 1,
    "bikeId": 2,
    "startTime": "2025-12-19T10:15:30.000Z",
    "endTime": null,
    "startLocation": {
      "latitude": 57.7831,
      "longitude": 14.1668
    },
    "endLocation": null,
    "status": "active"
  }
]
```

#### HTTP Codes

```
201: trip created successfully
500: server error
```

#### PUT /api/v1/trips/{id}

Ends a trip by ID.

Example:

PUT /api/v1/trips/5

#### Request

```
{
  "userId": 1,
  "bikeId": 2,
  "location": {
    "latitude": 57.7835,
    "longitude": 14.167
  }
}
```

#### Response

```
[
  {
    "id": 5,
    "userId": 1,
    "bikeId": 2,
    "startTime": "2025-12-19T10:15:30.000Z",
    "endTime": "2025-12-19T10:45:00.000Z",
    "startLocation": {
      "latitude": 57.7831,
      "longitude": 14.1668
    },
    "endLocation": {
      "latitude": 57.7835,
      "longitude": 14.167
    },
    "status": "completed"
  }
]
```

#### HTTP Codes

```
200: trip ended successfully
404: trip not found
500: server error
```

#### DELETE /api/v1/trips/{id}

Deletes a trip by ID.

Example:

DELETE /api/v1/trips/5

#### Response

```
204: No Content
```

#### HTTP Codes

```
204: trip deleted successfully
404: trip not found
500: server error
```

#### GET /api/v1/trips/user/{id}

Fetches all trips for a specific user.

Example:

GET /api/v1/trips/user/1

#### Response

```
[
  {
    "id": 5,
    "userId": 1,
    "bikeId": 2,
    "startTime": "2025-12-19T10:15:30.000Z",
    "endTime": "2025-12-19T10:45:00.000Z",
    "startLocation": {
      "latitude": 57.7831,
      "longitude": 14.1668
    },
    "endLocation": {
      "latitude": 57.7835,
      "longitude": 14.167
    },
    "status": "completed"
  }
]
```

#### HTTP Codes

```
200: list of trips
500: server error
```

#### GET /api/v1/trips/{id}

Fetches a trip by its ID.

Example:

GET /api/v1/trips/5

#### Response

```
{
  "id": 5,
  "userId": 1,
  "bikeId": 2,
  "startTime": "2025-12-19T10:15:30.000Z",
  "endTime": "2025-12-19T10:45:00.000Z",
  "startLocation": {
    "latitude": 57.7831,
    "longitude": 14.1668
  },
  "endLocation": {
    "latitude": 57.7835,
    "longitude": 14.167
  },
  "status": "completed"
}
```

#### HTTP Codes

```
200: trip found
500: server error
```

### Status codes för bikes:

![Status codes](./assets/status-codes.png)
