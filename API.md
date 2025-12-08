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

---

## API Endpoints

![API overview](./assets/api-overview.png)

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

#### DELETE /api/v1/users/{id}

Deletes a user by ID.

Example:

DELETE /api/v1/users/40

#### Response

```
status 204 No Content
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

#### GET /api/v1/cities/{id}

Get a specific city by ID.

Example:

GET /api/v1/cities/1

#### Response (Kommer att uppdateras med bikes_count, stations, och eventuellt annat efter diskussion)

```
[
    {
        "id": 1,
        "name": "Bankeryd",
        "latitude": "57.863142",
        "longitude": "14.127853"
    }
]
```

#### PUT /api/v1/cities/{id}

Admin only – Update a specific city by ID.

Example:

PUT /api/v1/cities/4

#### Request

```
{
    "name": "Uppsala City",
    "latitude": "59.858613",
    "longitude": "17.638744"
}

```

#### Response

```
[
    {
        "id": 4,
        "name": "Uppsala City",
        "latitude": "59.858613",
        "longitude": "17.638744"
    }
]
```

#### DELETE /api/v1/cities/{id}

Admin only – Deletes a city by ID.

Example:

DELETE /api/v1/cities/4

#### Response

```
status 204 No Content
```

### Bikes in a City

#### GET /api/v1/cities/{id}/bikes

Hämtar alla cyklar i en stad

Example:

GET /api/v1/cities/3/bikes

#### Response

```
[
    {
        "id": 5,
        "status": 10,
        "battery": 90,
        "location": "57.782700,14.161870",
        "occupied": 0,
        "city_id": 3
    },
    {
        "id": 6,
        "status": 10,
        "battery": 50,
        "location": "57.782700,14.161870",
        "occupied": 0,
        "city_id": 3
    }
]
```

#### GET /api/v1/cities/{id}/bike/{bikeId}

Hämtar en specifik cykel i en specifik stad.

Example:

GET /api/v1/cities/3/bike/5

```
{
    "id": 5,
    "status": 10,
    "battery": 90,
    "location": "57.782700,14.161870",
    "occupied": 0,
    "city_id": 3
}
```

### Bikes

This resource manages bikes in the system, including creating, reading, updating, and deleting bike information.

#### POST /api/v1/bikes

Admin only – Creates a new bike.

#### Request

```
{
    "status": 10,
    "battery": 0,
    "location": "57.8602,14.1240",
    "occupied": 0,
    "city_id": 1
}
```

#### Response

```
{
    "message": "Bike created",
    "id": 9
}
```

#### GET /api/v1/bikes

Get all bikes in the database.

#### Response

```
[
    {
        "id": 1,
        "status": 10,
        "battery": 100,
        "location": "57.7815,14.1657",
        "occupied": 0,
        "city_id": 1
    },
    {
        "id": 3,
        "status": 10,
        "battery": 100,
        "location": "57.782563,14.165719",
        "occupied": 0,
        "city_id": 2
    }
]
```

#### GET /api/v1/bikes/{id}

Get a bike by ID.

Example:

GET /api/v1/bikes/5

#### Response

```
{
    "id": 8,
    "status": 10,
    "battery": 0,
    "location": "57.8602,14.1240",
    "occupied": 0,
    "city_id": 1
}
```

#### PUT /api/v1/bikes/{id}

Updates all information of a bike by ID.

Example:

PUT /api/v1/bikes/8

#### Request

```
{
    "status": 10,
    "battery": 100,
    "location": "57.8602,14.1240",
    "occupied": 0,
    "city_id": 1
}
```

#### Response

```
{
    "message": "Bike updated" ---> kanske ändras till att returnera hela objektet.
}
```

#### DELETE /api/v1/bikes/{id}

Deletes a bike by ID.

Example:

DELETE /api/v1/bikes/5

#### Response

```
{
    "message": "Bike deleted" --> kanske ändras till status 204 no content
}
```

## Till teamet:

### Kommer att justeras härifrån och ner under själva programmeringen ⚠️ Pågående arbete!

Om någon skriver routrar i API:t och vill dokumentera dessa får ni gärna göra det och följa stilen så att dokumentationen blir så enhetlig som möjligt.

Strukturen är:

- Rubrik på resursen, t.ex. Users eller Cities

- Kort beskrivning av resursen

- Routrarna i ordningen: POST, GET, GET by ID, PUT, DELETE, sedan GET igen vid mixade resurser t.ex
  GET /api/v1/cities/{id}/bikes.

- Vissa routes är markerade som 'Admin only – '

### När dokumentationen för en resurs är klar, flytta den över den här texten. Tack!

### Get all bikes

#### GET /api/v1/bikes

#### Response

```
[
    { "id": 1, "cityId": 1, "status": 100, "battery": 85, "lat": 59.33, "lng": 18.07 },
    { "id": 2, "cityId": 1, "status": 400, "battery": 60, "lat": 59.35, "lng": 18.08 }
]
```

### Get a specific bike

#### GET /api/v1/bikes/{id}

#### Response

```
{
    "id": 1,
    "status": 100,
    "battery": 85,
    "position": { "lat": 59.33, "lng": 18.07 },
    "rentalId": null
}
```

### Update bike information

#### PUT /api/v1/bikes/{id}

#### Request

```
{
    "status": 600,
    "position": { "lat": 59.32, "lng": 18.09 }
}
```

#### Response

```
{ "message": "Bike updated successfully" }
```

### Get all stations

#### GET /api/v1/stations

#### Response

```
[
    {
        "id": 1,
        "city_id": 1,
        "name": "Central Station",
        "capacity": 20
    },
    {
        "id": 2,
        "city_id": 1,
        "name": "Old Town",
        "capacity": 15
    }
]
```

### Get a specific station

#### GET /api/v1/stations/{id}

#### Response

```
{ "id": 1, "cityId": 1, "name": "Central Station", "bikes": 10 }
```

### Add a new station

#### POST /api/v1/stations

**Admin only**

#### Request

```
{ "cityId": 1, "name": "Södermalm", "capacity": 25 }
```

#### Response

```
{ "message": "Station added", "id": 3 }
```

### Create a rental

#### POST /api/v1/bikes/{id}/rental

### Start a rental for a specific bike.

**Headers**

Authorization: Bearer <token>

#### Request

```
{ "userId": 45, "startLocation": "Central Station" }
```

#### Response

```
{
    "rentalId": 980,
    "bikeId": 1,
    "userId": 45,
    "startTime": "2025-11-12T10:20:00Z",
    "status": "active"
}
```

### End a rental

#### POST /api/v1/bikes/{id}/rental/end

**Headers**

Authorization: Bearer <token>

#### Request

```
{ "endLocation": "Haga", "duration": 14 }
```

#### Response

```
{
    "rentalId": 612,
    "totalCost": 30.50,
    "status": "completed"
}
```

### Get user rentals

#### GET /api/v1/users/{id}/rentals

**Headers**

Authorization: Bearer <token>

#### Response

Tidigare:

```
[
    { "rentalId": 980, "bikeId": 1, "duration": 14, "cost": 25.50 },
    { "rentalId": 975, "bikeId": 3, "duration": 22, "cost": 40.00 }
]
```

Kanske uppdateras till:

```
[
    {
    "rentalId": 980,
    "bikeId": 1,
    "startTime": "2024-12-01T10:15:00Z",
    "endTime": null,
    "duration": 14,
    "cost": 25.50,
    "status": "active"
    },
    {
    "rentalId": 975,
    "bikeId": 3,
    "startTime": "2024-11-28T14:30:00Z",
    "endTime": "2024-11-28T14:52:00Z",
    "duration": 22,
    "cost": 40.00,
    "status": "completed"
    }
]
```

### Update user balance

#### PATCH /api/v1/users/{id}/balance

#### Request

```
{ "amount": 50.0 }
```

#### Response

```
{ "message": "Balance updated", "newBalance": 170.0 }
```

### Create a payment

#### POST /api/v1/payments

**Headers**

Authorization: Bearer <token>

#### Request

```
{ "userId": 45, "amount": 100.0, "method": "card" }
```

#### Response

```
{ "message": "Payment processed", "paymentId": 3002 }
```

### Get payment details

#### GET /api/v1/payments/{id}

#### Response

```
{
    "paymentId": 1001,
    "userId": 45,
    "amount": 100.0,
    "date": "2025-11-12T11:00:00Z",
    "method": "card"
}
```

### Get all zones

#### GET /api/v1/zones

#### Response

```
[
    { "id": 1, "cityId": 1, "type": "allowed", "name": "Central Station" }
]
```

### Add a new zone

#### POST /api/v1/zones

**Admin only**

#### Request

```
{ "cityId": 1, "type": "free_parking", "name": "Grönsakstorget" }
```

#### Response

```
{ "message": "Zone added successfully", "id": 3 }
```

### Authentication

OAuth 2.0 is used for authentication.
Obtain a token by registering or logging in, then include it in each request:

Authorization: Bearer <token>

### Register

**POST /oauth/register**

Register a new user via OAuth.

#### Request

#### Response

### Login

**POST /oauth/login**

Authenticate a user and receive an access token.

#### Request

#### Response

### Status codes

![Status codes](./assets/status-codes.png)

### Example Error Response

```
{
"error": "Unauthorized",
"message": "Missing or invalid access token",
"status": 401
}
```
