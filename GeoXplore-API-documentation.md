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

### POST /user-management/user/create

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


### POST /user-management/password/change

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Takes old and new password.

```json
{
  "oldPassword":"password123",
  "newPassword":"xadB34Afe"
}
```

Returns success on successful password change.

```json
{
  "message": "success"
}
```

### POST /user/home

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
Returns user chest list from actual day. Single chest contains chest id, longitude, latitude, date it was randomized and eventually found (can be null) and if chest was opened. It also contatins value of the chest - a numer from 1 to 4

1. common
2. rare
3. epic
4. legendary

```json
[
    {
        "id": 9,
        "longitude": 1199.998555311697,
        "latitude": 1000.0019179812289,
        "dateCreated": "2018-05-29",
        "dateFound": null,
        "opened": false,
        "value": 1
    },
    {
        "id": 10,
        "longitude": 1200.0038486625235,
        "latitude": 1000.0050317256711,
        "dateCreated": "2018-05-29",
        "dateFound": null,
        "opened": false,
        "value": 2
    },
    {
        "id": 11,
        "longitude": 1200.0054777858104,
        "latitude": 1000.0005848907276,
        "dateCreated": "2018-05-29",
        "dateFound": null,
        "opened": false,
        "value": 3
    },
    {
        "id": 12,
        "longitude": 1199.99976,
        "latitude": 999.99976,
        "dateCreated": "2018-05-29",
        "dateFound": null,
        "opened": false,
        "value": 4
    }
]
```

### GET /user/statictics

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Returns user statistics containing username, exp, level, exp precentage to next level and number of overall opened chests.

```json
{
    "username": "test",
    "experience": 566,
    "level": 12,
    "toNextLevel": 3.767123287671233,
    "friends": 1,
    "openedOverallChests": 8,
    "chestStats": {
        "openedOverallCommonChests": 2,
        "openedOverallRareChests": 1,
        "openedOverallEpicChests": 1,
        "openedOverallLegendaryChests": 1,
        "openedLastWeekChests": 4
    }
}
```

### POST /user/chest/open/{id}

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Takes chest **id** as path parameter.

`/chest/open/34`

Returns exp gained from chest.

```json
{
  "expGained": 50
}
```

### GET /user/home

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

### GET /community/friend/find/{usernamePart}

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Searches for usernames containing given string (at least 3 characters, case insensitive).

```json
[
  "testes",
  "testestes"
]
```

### GET /community/ranking

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Returns all user list with usernames, levels and number of opened chests. Can be sorted and paged:

```
/community/ranking?page=0&size=10&sort=place,DESC
```

```json
[
    {
        "username": "test2",
        "level": 1,
        "openedChests": 0,
        "lastWeekChests": 0
    },
    {
        "username": "test3",
        "level": 2,
        "openedChests": 3,
        "lastWeekChests": 2
    },
    {
        "username": "test",
        "level": 12,
        "openedChests": 8,
        "lastWeekChests": 4
    }
]
```

### GET /community/friends

Requied headers:

```
Content-Type: application/json
Authorization: <jwttoken>
```

Returns friend list. Can be sorted and paged:

```
/community/friends?page=0&size=10&sort=username,DESC
```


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

### POST /community/friend/add/{username}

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
