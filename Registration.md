For registration use POST `/registry` request.  

If the user already exists, an exception will be raised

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
`Content-type: application/json; charset=UTF-8`
***
#### Example raw request
```http request
POST /api/1.1/registry HTTP/1.1
Host: https://example.ru
Content-Type: application/json; charset=UTF-8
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
        "type": "users",
        "id": 11,
        "attributes": {
             "user_id": 11,
             "user_login": "stalin",
             "user_reg_date": "2021-07-05T23:59:36+03:00",
             "user_last_date": "2021-07-07T13:14:54+03:00"
        },
        "links": {
            "self": "https:\/\/example.com\/api\/1.1\/users\/11"
        }
    }],
    "meta": {
        "timestamp": "2021-07-07T13:14:54+03:00",
        "hash": "58e8480aa90aa6918454dead369039c3203ac3b5"
    }
}
```