## Public services

### /login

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
  "token":"token"
}
```

### /user-management/create-user

## User services

### /user/

###  /community/