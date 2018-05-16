## Public services

### POST /login

Requied headers:

```
Content-Type: application/json
```

Takes username and password as parameters.

```json
{
  "username":"exampleusername",
  "password":"examplepassword"
}
```

Returns token needed for any user-restricted service.

```json
{
  "token":"Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJkandvanRhcyIsImV4cCI6MTUyNDkxMzY3M30.V1c6rzBNrZ95YGYKpV53SKHn1CK947bZEQyDK-sMFCLjKKcNes4GUtJZhiuix8CHRdPHSRWilgZzwTBNjVffPQ"
}
```

### POST /user-management/create-user

Requied headers:

```
Content-Type: application/json
```

Takes username (**4 to 16 characters**, must be unique in database), email and password.

```json
{
  "username":"exampleusername",
  "email":"example@email.com",
  "password":"examplepassword"
}
```

Returns success on successful user creation

```json
{
    "message": "success"
}
```

## User services

### POST /user/set-home

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Takes longitude and latitude (doubles).

```json
{
  "longitude":"1000",
  "latitude":"1000"
}
```

Returns success on successful  home set.

```json
{
  "message": "success"
}
```

### GET /user/chests

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Home location needs to be set first.
Returns user chest list from actual day. Single chest contains chest id, longitude, latitude, date it was randomized and eventually found (can be null) and if chest was opened.

```json
[
  {
    "id": 29,
    "longitude": 1000.0036437989069,
    "latitude": 1000.0024638400686,
    "dateCreated": "2018-05-16",
    "dateFound": null,
    "opened": false
  },
  {
    "id": 30,
    "longitude": 1000.005017396082,
    "latitude": 1000.0047352560188,
    "dateCreated": "2018-05-16",
    "dateFound": null,
    "opened": false
  },
  {
    "id": 31,
    "longitude": 999.9990882984281,
    "latitude": 999.997941250678,
    "dateCreated": "2018-05-16",
    "dateFound": null,
    "opened": false
  },
  {
    "id": 32,
    "longitude": 999.99976,
    "latitude": 999.99976,
    "dateCreated": "2018-05-16",
    "dateFound": null,
    "opened": false
  }
]
```

### GET /user/my-statictics

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Returns user statistics containing username, exp, level, exp precentage to next level and number of overall opened chests.

```json
{
  "username": "djwojtas",
  "experience": 72,
  "level": 2,
  "toNextLevel": 3.149606299212598,
  "openedChests": 3
}
```

### POST /user/open-chest/{id}

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Takes chest **id** as path parameter.

`/user/open-chest/34`

Returns exp gained from chest.

```json
{
  "expGained": 50
}
```

### GET /user/get-home

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Returns last set home location.

```json
{
  "longitude": "1000.0",
  "latitude": "1000.0"
}
```

### GET /community/ranking

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Returns all user list with usernames, levels and number of opened chests.

```json
[
  {
     "username": "qqqq",
     "level": 1,
     "openedChests": 33
  },
  {
    "username": "wwww",
    "level": 1,
    "openedChests": 0
  },
  {
    "username": "epyepy123",
    "level": 1,
    "openedChests": 28
  }
]
```

### GET /community/get-friends

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Returns friend list.

```json
[
    {
        "username": "rysiek",
        "level": 2,
        "openedChests": 2
    },
    {
        "username": "alal",
        "level": 4,
        "openedChests": 46
    }
]
```

### POST /community/add-friend/{username}

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Takes **username** as path variable.

Returns success on successful friend addition.

```json
{
  "message": "success"
}
```

