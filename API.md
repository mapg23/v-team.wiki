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
   - [GET /api/v1/users/count](#get-apiv1userscount)
   - [GET /api/v1/users/{id}](#get-apiv1usersid)
   - [PUT /api/v1/users/{id}](#put-apiv1usersid)
   - [PATCH /api/v1/users/{id}](#patch-apiv1usersid)
   - [DELETE /api/v1/users/{id}](#delete-apiv1usersid)

2. [Cities](#cities)
   - [GET /api/v1/cities](#get-apiv1cities)
   - [GET /api/v1/cities/{id}](#get-apiv1citiesid)
   - [GET /api/v1/cities/{id}/bikes](#get-apiv1citiesidbikes)
   - [GET /api/v1/cities/{id}/stations](#get-apiv1citiesidstations)
   - [GET /api/v1/cities/{id}/parkings](#get-apiv1citiesidparkings)
   - [GET /api/v1/cities/{id}/bike/{bikeId}](#get-apiv1citiesidbikebikeid)
3. [Bikes](#bikes)
   - [GET /api/v1/bikes](#get-apiv1bikes)
   - [GET /api/v1/bikes/{id}](#get-apiv1bikesid)
   - [GET /api/v1/bikes/count](#get-apiv1bikescount)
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
   - [POST /api/v1/auth/register](#post-apiv1authregister)
   - [POST /api/v1/auth/login](#post-apiv1authlogin)
7. [Payments](#payments)
   - [POST /api/v1/payment/create-intent](#post-apiv1paymentcreate-intent)
   - [POST /api/v1/payment/payment-success](#post-apiv1paymentpayment-success)
   - [GET /api/v1/payments/user/{id}](#get-apiv1paymentsuserid)
8. [Trips](#trips)
   - [POST /api/v1/trips/start](#post-apiv1tripsstart)
   - [GET /api/v1/trips](#get-apiv1trips)
   - [DELETE /api/v1/trips/{id}](#delete-apiv1tripsid)
   - [GET /api/v1/trips/user/{id}](#get-apiv1tripsuserid)
   - [GET /api/v1/trips/{id}](#get-apiv1tripsid)
9. [Prices](#prices)
   - [POST /api/v1/prices](#post-apiv1prices)
   - [GET /api/v1/prices/{cityId}](#get-apiv1pricescityid)
   - [PUT /api/v1/prices/{cityId}](#put-apiv1pricescityid)
10. [Wallets](#wallets)
    - [GET /api/v1/wallets/user/{id}](#get-apiv1walletsuserid)
11. [Status codes for bikes](#status-codes-for-bikes)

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
        "id": 12,
        "username": "Anna Svensson",
        "email": "anna@example.com",
        "role": "user"
    }
]
```

#### HTTP Codes

```
201: Created
400: Validation error (missing fields or invalid email)
500: Server error
```

#### GET /api/v1/users

Gets all users in the database, with pagination.

Example:

```
GET /api/v1/users?page=1&limit=50

```

**Query parameters:**

- `page` (optional, default 1)
- `limit` (optional, default 50)

#### Response

```
{
  "page": 1,
  "limit": 50,
  "total": 123,
  "users": [
    {
      "id": 1,
      "username": "alice",
      "email": "alice@example.com"
    },
    {
      "id": 2,
      "username": "bob",
      "email": "bob@example.com"
    }
  ]
}

```

#### HTTP Codes

```
200: OK
400: Invalid email format
500: Server error
```

#### GET /api/v1/users/count

Gets the number of users in the database.

#### Response

```
{
    "total": 100
}
```

#### HTTP Codes

```
200: OK
500: Server error
```

#### GET /api/v1/users/{id}

Get a user by ID.

Example:

GET /api/v1/users/2

#### Response

```
[
    {
        "id": 2,
        "username": "bob",
        "email": "bob@example.com",
        "role": "user"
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

PUT /api/v1/users/2

#### Request

```
{
    "username": "bob",
    "email": "bob@example.com",
    "role": "admin"
}
```

#### Response

```
[
    {
        "id": 2,
        "username": "bob",
        "email": "bob@example.com",
        "role": "admin"
    }
]
```

#### HTTP Codes

```
200: OK
400: Invalid user ID
500: Server error
```

#### PATCH /api/v1/users/{id}

Updates part of a user’s information by ID.

Example:

PATCH /api/v1/users/40

#### Request

```
{
    "username": "bob",
    "email": "bobby@example.com",
    "role": "admin"
}

```

#### Response

```
[
    {
        "id": 2,
        "username": "bob",
        "email": "bobby@example.com",
        "role": "admin"
    }
]
```

#### HTTP Codes

```
200: OK
400: Invalid user ID
500: Server error
```

#### DELETE /api/v1/users/{id}

Deletes a user by ID.

Example:

DELETE /api/v1/users/1

#### Response

```
204 No Content
```

#### HTTP Codes

```
204: No Content
400: Invalid user ID
500: Server error
```

### Cities

This resource manages cities in the system, including creating, reading, updating, and deleting city information.

#### POST /api/v1/cities

Creates a new city.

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
201: OK
400: Name is missing
404: City not found via geocoding
409: City already exists
500: Server error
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
200: OK
500: Server error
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
200: OK
400: Invalid city ID
404: Not found
500: Server error
```

#### DELETE /api/v1/cities/{id}

Deletes a city by ID.

Example:

DELETE /api/v1/cities/4

#### Response

```
204 No Content
```

#### HTTP Codes

```
204: No Content
400: Invalid city ID
500: Server error
```

### Bikes in a City

#### GET /api/v1/cities/{id}/bikes

Get all bikes in a city with pagination.

Example:

GET /api/v1/cities/3/bikes?page=1&limit=2

#### Response

```
{
    "page": 1,
    "limit": 2,
    "total": 6,
    "bikes": [
        {
            "id": 5,
            "status": 10,
            "battery": 55,
            "latitude": "57.783100",
            "longitude": "14.166800",
            "occupied": 0,
            "city_id": 3,
            "current_zone_type": null,
            "current_zone_id": null
        },
        {
            "id": 6,
            "status": 10,
            "battery": 49,
            "latitude": "57.782100",
            "longitude": "14.164900",
            "occupied": 0,
            "city_id": 3,
            "current_zone_type": null,
            "current_zone_id": null
        }
    ]
}
```

#### HTTP Codes

```
200: OK
404: Not found
500: Server error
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
200: OK
400: Invalid city ID
404: Not found
500: Server error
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
200: OK
400: Invalid city ID
404: Not found
500: Server error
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
200: OK
404: City or bike not found
500: Server error
```

### Bikes

This resource manages bikes in the system, including creating, reading, updating, and deleting bike information.

#### POST /api/v1/bikes

Creates a new bike.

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
201: Created
400: Missing or invalid fields
500: Server error
```

#### GET /api/v1/bikes

Gets all bikes with pagination.

Example:

GET /api/v1/bikes?page=1&limit=3

**Query parameters:**

- `page` (optional, default 1)
- `limit` (optional, default 50)

#### Response

```
{
    "page": 1,
    "limit": 3,
    "total": 6,
    "bikes": [
        {
            "id": 1,
            "status": 10,
            "battery": 100,
            "latitude": "57.862500",
            "longitude": "14.127750",
            "occupied": 0,
            "city_id": 1,
            "current_zone_type": "parking",
            "current_zone_id": 1
        },
        {
            "id": 2,
            "status": 10,
            "battery": 100,
            "latitude": "57.863500",
            "longitude": "14.129200",
            "occupied": 0,
            "city_id": 1,
            "current_zone_type": "charging",
            "current_zone_id": 1
        },
        {
            "id": 3,
            "status": 10,
            "battery": 92,
            "latitude": "57.916500",
            "longitude": "14.053400",
            "occupied": 0,
            "city_id": 2,
            "current_zone_type": null,
            "current_zone_id": null
        }
    ]
}
```

#### HTTP Codes

```
200: OK
500: Server error
```

#### GET /api/v1/bikes/count

Gets the number of bikes in the database.

#### Response

```
{
    "total": 100
}
```

#### HTTP Codes

```
200: OK
500: Server error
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
200: OK
400: Invalid bike ID
404: Not found
500: Server error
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
200: OK
400: Invalid bike ID or invalid zone
404: Not found
500: Server error
```

#### DELETE /api/v1/bikes/{id}

Deletes a bike by ID.

Example:

DELETE /api/v1/bikes/5

#### Response

```

204 No Content

```

#### HTTP Codes

```

204: No Content
400: Invalid bike ID
404: Not found
500: Server error

```

#### PUT /api/v1/bikes/{id}/move

Moves a bike to a different zone.

Example:

PUT /api/v1/bikes/1/move

#### Request

```

{
    "zoneType": "charging",
    "zoneId": 1,
}

```

#### Response

```
{
    "id": 1,
    "status": 10,
    "battery": 88,
    "latitude": "57.863500",
    "longitude": "14.129200",
    "occupied": 0,
    "city_id": 1,
    "current_zone_type": "charging",
    "current_zone_id": 1
}

```

#### HTTP Codes

```
200: OK
400: Invalid zone type, zone ID, or coordinates
404: Not found
500: Server error
```

### Stations

This resource handles all station-related operations such as creating, listing, updating, and deleting stations.

#### POST /api/v1/stations

Creates a new station.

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
201: Created
400: Missing required fields or invalid data
404: Not found
500: Server error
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
200: OK
500: Server error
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
200: OK
400: Invalid station ID
404: Not found
500: Server error
```

#### PUT /api/v1/stations/{id}

Updates a station by its ID.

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
200: OK
400: Invalid station ID
404: Not found
500: Server error
```

#### DELETE /api/v1/stations/{id}

Deletes a station by its ID.

Example:

DELETE /api/v1/stations/5

#### Response

```
204 No Content
```

#### HTTP Codes

```
204: No Content
400: Invalid station ID
404: Not found
500: Server error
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
200: OK
400: Invalid station ID
404: Not found
500: Server error
```

### Parkings

This resource manages parking zones within cities, including creating, listing, updating, and deleting parking areas.

#### POST /api/v1/parkings

Creates a new parking zone.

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
201: Created
400: Missing required fields
404: Not found
500: Server error
```

### GET /api/v1/parkings

Gets all parking zones.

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
200: OK
500: Server error
```

### GET /api/v1/parkings/{id}

Gets a specific parking zone by its ID.

Example:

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
200: OK
400: Invalid parking ID
404: Not found
500: Server error
```

### PUT /api/v1/parkings/{id}

Updates a parking zone by its ID.

Example:

```
PUT /api/v1/parkings/2
```

#### Request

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
200: OK
400: Invalid parking ID
404: Not found
500: Server error
```

### DELETE /api/v1/parkings/{id}

Deletes a parking zone by its ID.

Example:

```
DELETE /api/v1/parkings/2
```

#### Response

```
204 No Content
```

#### HTTP Codes

```
204: No Content
400: Invalid parking ID
404: Not found
500: Server error
```

### GET /api/v1/parkings/{id}/bikes

Gets all bikes in a specific parking zone.

Example:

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
200: OK
400: Invalid parking ID
404: Not found
500: Server error
```

### Auth

This resource handles authentication and authorization for users. It provides endpoints for registering new users, logging in via email/password, OAuth login, and generating encrypted states for OAuth flows. It issues JWTs for authenticated sessions and ensures input validation for security.

### POST /api/v1/auth/register

Registers a new user in the system with authentication.

#### Request

```
{
  "email": "test2@example.com",
  "password": "password123",
  "username": "testuser"
}
```

#### Response

```
[
    {
        "id": 5,
        "username": "testuser",
        "email": "test2@example.com",
        "role": "user"
    }
]
```

#### HTTP Codes

```
200: OK
400: Validation error (invalid fields or user already exists)
500: Server error
```

### POST /api/v1/auth/login

Logs in a user using email/password credentials. Returns a JWT if successful.

#### Request

```
{
  "email": "test2@example.com",
  "password": "password123"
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
200: OK
401: Invalid credentials
500: Server error
```

### Payments

This resource manages user payments through Stripe, including creating payment intents and updating user wallet balances after successful payments.

#### POST /api/v1/payment/create-intent

Creates a Stripe payment intent.

#### Request

```
{
    "amount": 1000,
    "id": 1
}

```

id – ID of the user making the payment

amount – Payment amount in öre (e.g., 1000 = 10.00 SEK)

#### Response

```
{
    "clientSecret": "pi_3SovaqEthuRq4UFn0njOJt4B_secret_YmorXuw7xjQlpH70wiuEn169c"
}
```

#### HTTP Codes

```
200: OK
500: Server error
```

#### POST /api/v1/payment/payment-success

**_ Only to use in development _**
Validates outcome of payment intent and adds payment to users wallet.

#### Request

```
{
    "userId": 1
    "intentId": "pi_3SovaqEthuRq4UFn0njOJt4B_secret_YmorXuw7xjQlpH70wiuEn169c"
    "status": "succeeded",
}

```

id – ID of the user making the payment

amount – Payment amount in öre (e.g., 1000 = 10.00 SEK)

#### Response

```
{
    added: 250.00,
    balance: 255.00
}
```

#### HTTP Codes

```
200: OK
500: Server error
```

#### GET /api/v1/payments/user/{id}

Example:

```
GET /api/v1/payments/user/2
```

Returns balance for a specific user.

#### Response

```
{
    "id": 2,
    "user_id": 2,
    "balance": "57.00"
}
```

#### HTTP codes

```
200: OK
500: Server error
```

### Trips

This resource manages user trips. It allows starting, ending, fetching, and deleting trips, as well as retrieving all trips for a specific user.

#### POST /api/v1/trips/start

Starts a new trip.

#### Request

```
{
  "userId": 1,
  "bikeId": 2
}
```

#### Response

```
{
    "id": 6,
    "scooter_id": 2,
    "user_id": 1,
    "start_time": "2026-01-12T23:06:54.000Z",
    "start_latitude": "57.862500",
    "start_longitude": "14.127750",
    "start_zone_type": "parking"
}
```

#### HTTP Codes

```
201: Created
500: Server error
```

#### GET /api/v1/trips/bike/{id}/current-cost

Retrieves the cost of a trip for the specified bike ID.

Example:

GET /api/v1/trips/bike/2/current-cost

#### Response

```
"93.13"
```

#### HTTP Codes

```
200: OK
404: Not found
500: Server error
```

#### POST /api/v1/trips/bike/{id}/end

Ends the trip for the specified bike ID.

Example:

POST /api/v1/trips/bike/2/end

```
{
    "id": 7,
    "user_id": 1,
    "scooter_id": 2,
    "cost": "121.69",
    "payment_status": "paid",
    "start_latitude": "57.862500",
    "start_longitude": "14.127750",
    "start_zone_type": "parking",
    "end_latitude": "57.862500",
    "end_longitude": "14.127750",
    "end_zone_type": "parking",
    "start_time": "2026-01-12T23:06:54.000Z",
    "end_time": "2026-01-12T23:47:56.000Z"
}
```

#### HTTP Codes

```
200: OK
404: Not found
500: Server error
```

#### DELETE /api/v1/trips/{id}

Deletes a trip with a given ID.

Example:

DELETE /api/v1/trips/1

#### Response

```
204 No Content
```

#### HTTP Codes

```
204: No Content
404: Not Found
500: Server error
```

#### GET /api/v1/trips/bikes-in-use

Returns all bikes that are currently in use (i.e., bikes with active trips).

#### Response

```
[
    {
        "id": 2,
        "scooter_id": 1,
        "user_id": 1,
        "start_time": "2026-01-12T18:21:37.000Z",
        "start_latitude": "57.863800",
        "start_longitude": "14.128300",
        "start_zone_type": "parking"
    }
]
```

#### HTTP Codes

```
200: OK
500: Server error
```

#### GET /api/v1/trips

Returns all trips.

#### Response

```
[
    {
        "id": 2,
        "user_id": 1,
        "scooter_id": 1,
        "cost": "18.75",
        "payment_status": "unpaid",
        "start_latitude": "57.860800",
        "start_longitude": "14.127500",
        "start_zone_type": null,
        "end_latitude": "57.861900",
        "end_longitude": "14.128300",
        "end_zone_type": null,
        "start_time": "2025-01-11T14:05:00.000Z",
        "end_time": "2025-01-11T14:18:00.000Z"
    },
    {
        "id": 3,
        "user_id": 1,
        "scooter_id": 1,
        "cost": "32.00",
        "payment_status": "unpaid",
        "start_latitude": "57.862300",
        "start_longitude": "14.129200",
        "start_zone_type": null,
        "end_latitude": "57.863400",
        "end_longitude": "14.130100",
        "end_zone_type": null,
        "start_time": "2025-01-12T19:40:00.000Z",
        "end_time": "2025-01-12T20:05:00.000Z"
    }
]
```

#### HTTP Codes

```
200: OK
500: Server error
```

#### GET /api/v1/trips/user/{id}

Retrieves all trips for a specific user by their user ID.

Example:

GET /api/v1/trips/user/1

#### Response

```
[
    {
        "id": 2,
        "user_id": 1,
        "scooter_id": 1,
        "cost": "18.75",
        "payment_status": "unpaid",
        "start_latitude": "57.860800",
        "start_longitude": "14.127500",
        "start_zone_type": null,
        "end_latitude": "57.861900",
        "end_longitude": "14.128300",
        "end_zone_type": null,
        "start_time": "2025-01-11T14:05:00.000Z",
        "end_time": "2025-01-11T14:18:00.000Z"
    },
    {
        "id": 3,
        "user_id": 1,
        "scooter_id": 1,
        "cost": "32.00",
        "payment_status": "unpaid",
        "start_latitude": "57.862300",
        "start_longitude": "14.129200",
        "start_zone_type": null,
        "end_latitude": "57.863400",
        "end_longitude": "14.130100",
        "end_zone_type": null,
        "start_time": "2025-01-12T19:40:00.000Z",
        "end_time": "2025-01-12T20:05:00.000Z"
    }
]
```

#### HTTP Codes

```
200: OK
500: Server error
```

#### GET /api/v1/trips/{id}

Example:
GET /api/v1/trips/2

Retrieves a trip by its trip ID.

#### Response

```
[
    {
        "id": 2,
        "user_id": 1,
        "scooter_id": 1,
        "cost": "18.75",
        "payment_status": "unpaid",
        "start_latitude": "57.860800",
        "start_longitude": "14.127500",
        "start_zone_type": null,
        "end_latitude": "57.861900",
        "end_longitude": "14.128300",
        "end_zone_type": null,
        "start_time": "2025-01-11T14:05:00.000Z",
        "end_time": "2025-01-11T14:18:00.000Z"
    }
]
```

#### HTTP Codes

```
200: OK
500: Server error
```

### Prices

This resource manages pricing for cities. It allows creating, updating, and retrieving pricing information such as start fees, minute fees, parking fees, and discount multipliers for a specific city.

#### GET /api/v1/prices/{cityId}

Retrieves the prices for a specific city.

Example:

GET /api/v1/prices/1

#### Response

```
{
    "id": 1,
    "city_id": 1,
    "start_fee": "15.00",
    "minute_fee": "2.60",
    "parking_fee": "75.00",
    "discount_multiplier": "0.5"
}
```

#### HTTP codes

```
200: OK
404: Not found
500: Server error
```

#### POST /api/v1/prices

Creates price settings for a city.

#### Request

```
{
    "cityId": 1,
    "startFee": 10,
    "minuteFee": 2,
    "parkingFee": 5,
    "discountMultiplier": 0.9
}
```

#### Response

```
{
    "result": "success"
}
```

#### HTTP Codes

```
201: Created
500: Server error
```

#### PUT /api/v1/prices/{cityId}

Updates the price settings for a specific city.

Example:

PUT /api/v1/prices/1

#### Request

```
{
    "start_fee": 15,
    "minute_fee": 3,
    "parking_fee": 7,
    "discount_multiplier": 0.85
}
```

#### Response

```
{
    "ok": true
}
```

#### HTTP Codes

```
200: OK
404: Not found
500: Server error
```

### Wallets

This resource manages user wallets. It allows retrieving the current balance for a specific user.

#### GET /api/v1/wallets/user/{id}

Returns balance for a specific user.

Example:

GET /api/v1/wallets/user/2

#### Response

```
{
    "id": 2,
    "user_id": 2,
    "balance": "57.00"
}
```

#### HTTP Codes

```
200: OK
500: Server error
```

### Status codes for bikes

![Status codes](./assets/status-codes.png)
