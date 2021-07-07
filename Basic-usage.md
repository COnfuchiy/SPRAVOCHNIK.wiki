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

**Method**: GET

**Request URL**: `/users/{Id}` 

Parametrs: `Id`(integer)

**NOTE** `Id = 0` refer to the current (authorized) user 

**Request body**: None

#### Response data

See [Users](https://github.com/COnfuchiy/SPRAVOCHNIK#user)

#### Example
```http request
GET /api/1.1/users/2 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Get all users

**Method**: GET

**Request URL**: `/users` 

Parametrs: None

**Request URL with pagination**: `/users?page[size]={pageSize}&page[num]={pageNum}`

Parametrs: `pageSize`(integer), `pageNum`(integer)

**Request body**: None

#### Response data

See [Users](https://github.com/COnfuchiy/SPRAVOCHNIK#user)

#### Example
```http request
GET /api/1.1/users?page[size]=4&page[num]=12 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Update user by Id

**Method**: PATCH

**Request URL**: `/users/{Id}` 

Parametrs: `Id`(integer) 

**Use only `Id = 0`!**

**NOTE** `Id = 0` refer to the current (authorized) user 

**Request body**: 

```json
{
    "userPassword":"123",
}
```

#### Response data

None

#### Example
```http request
PATCH /api/1.1/users/12 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Get all current user directory nodes

**Method**: GET

**Request URL**: `/nodes` 

Parametrs: None

**Request URL with pagination**: `/nodes?page[size]={pageSize}&page[num]={pageNum}`

Parametrs: `pageSize`(integer), `pageNum`(integer)

**Request body**: None

#### Response data

See [Nodes](https://github.com/COnfuchiy/SPRAVOCHNIK#nodes)

#### Example
```http request
GET /api/1.1/nodes HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Get directory node by Id

**Method**: GET

**Request URL**: `/nodes/{Id}` 

**You can only get a post if it is public or owned by the current user**

Parametrs: `Id`(integer)

**Request URL with pagination**: `/nodes?page[size]={pageSize}&page[num]={pageNum}`

Parametrs: `pageSize`(integer), `pageNum`(integer)

**Request body**: None

#### Response data

See [Nodes](https://github.com/COnfuchiy/SPRAVOCHNIK#nodes)

#### Example
```http request
GET /api/1.1/nodes/42 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Create directory node 

**Method**: POST

**Request URL**: `/nodes` 

Parametrs: None

**Request body**: 

```json
{
    "nodeName": "Yuri",
    "nodeLastName": "Gagarin",
    "nodePatronymic": "Alekseevich",
    "nodeCompany": "SSSR",
    "nodePhone": "663362",
    "nodeEmail": "-",
    "isPublic": true
}
```
**Required field**: `nodePhone`, `isPublic`

#### Response data

See [Nodes](https://github.com/COnfuchiy/SPRAVOCHNIK#nodes)

#### Example
```http request
POST /api/1.1/nodes HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
### Update directory node by id

**Method**: PATCH

**Request URL**: `/nodes/{id}` 

Parametrs: `Id`(integer)

**Request body**: 

```json
{
    "nodeName": "Yuri",
    "nodeLastName": "Gagarin",
    "nodePatronymic": "Alekseevich",
    "nodeCompany": "SSSR",
    "nodePhone": "663362",
    "nodeEmail": "-",
    "isPublic": true
}
```

#### Response data

See [Nodes](https://github.com/COnfuchiy/SPRAVOCHNIK#nodes)

#### Example
```http request
PATCH /api/1.1/nodes/32 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```