### /login

Requied headers:

Content-Type: application/json

Takes username and password as parameters.

{
  "username":"exampleusername",
  "password":"examplepassword"
)

Returns token needed for any user-restricted service.

```json
{
  "token":"token"
}
```
