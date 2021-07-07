**Authorization** is represented by JWT tokens. 

For authorization use POST `/auth` request.  

#### Required POST data

`userLogin`, `userPassword`

The request body **MUST** be as follows:
```json
{
    "userLogin":"user_login_here",
    "userPassword":"user_password_here"
}
```
#### Required headers  
`Content-type: application/x-www-form-urlencoded; charset=UTF-8`
***
#### Example raw request
```http request
POST /api/1.1/auth HTTP/1.1
Host: https://example.ru
Content-Type: application/json
Content-Length: 51

{
    "userLogin":"123",
    "userPassword":"123"
}
```
#### Success response
```json
{
    "jsonapi": {
        "version": "1.0"
    },
    "data": [{
        "token": "dfhershstdghnrhnxrh",
        "userId": 4,
        "setIn": "2021-07-07T13:14:54+03:00",
        "expiresIn": "2021-07-07T15:14:54+03:00"
    }],
    "meta": {
        "timestamp": "2021-07-07T13:14:54+03:00",
        "hash": "58e8480aa90aa6918454dead369039c3203ac3b5"
    }
}
```

