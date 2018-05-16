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

### /user/set-home
### /user/chests
### /user/my-statictics
### /user/open-chest/{id}
### /user/get-home

### /community/ranking
### /community/get-friends
### /community/add-friend/{username}
