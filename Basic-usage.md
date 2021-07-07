### Confirm authorization 

To confirm authorization, an authorization header with JWT token must be passed in each request. Otherwise, you will get an authorization error.

JWT authorization token can be obtained from the field "token" after authorization. See [Authorization](https://github.com/COnfuchiy/SPRAVOCHNIK/wiki/Authorization) 

#### Example
```http request
GET /api/1.1/users HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Get user by Id

**Request URL**: `/users/{Id}` 

Parametrs: Id(integer)

**NOTE** `Id = 0` refer to the current (authorized) user 

**Request body**: None

#### Example
```http request
GET /api/1.1/usersusers?page[size]=4&page[num]=12 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Get all users

**Request URL**: `/users` 

Parametrs: None

**Request URL with pagination**: `/users?page[size]={pageSize}&page[num]={pageNum}`

Parametrs: pageSize(integer), pageNum(integer)

**Request body**: None

#### Example
```http request
GET /api/1.1/usersusers?page[size]=4&page[num]=12 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```