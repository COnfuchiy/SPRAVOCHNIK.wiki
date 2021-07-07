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

Empty response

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

**You can only get a node if it is public or owned by the current user**

Parametrs: `Id`(integer)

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
Required field: `nodePhone`, `isPublic`

#### Response data

See [Nodes](https://github.com/COnfuchiy/SPRAVOCHNIK#nodes)

#### Example
```http request
POST /api/1.1/nodes HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Update directory node by id

**Method**: PATCH

**Request URL**: `/nodes/{id}` 

**You can only update a node if it owned by the current user**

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

You can send any fields in any order

#### Response data

None

#### Example
```http request
PATCH /api/1.1/nodes/32 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Delete directory node by id

**Method**: DELETE

**Request URL**: `/nodes/{id}` 

**You can only delete a node if it owned by the current user**

Parametrs: `Id`(integer)

**Request body**: None

#### Response data

Empty response  

#### Example
```http request
DELETE /api/1.1/nodes/32 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Get all public directory nodes

**Method**: GET

**Request URL**: `/nodes/public` 

Parametrs: None

**Request URL with pagination**: `/nodes/public?page[size]={pageSize}&page[num]={pageNum}`

Parametrs: `pageSize`(integer), `pageNum`(integer)

**Request body**: None

#### Response data

See [Nodes](https://github.com/COnfuchiy/SPRAVOCHNIK#nodes)

#### Example
```http request
GET /api/1.1/nodes/public HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Get all directory node addresses

**Method**: GET

**Request URL**: `/nodes/{Id}/addresses` 

**You can only get a node if it is public or owned by the current user**

Parametrs: `Id`(integer)

**Request URL with pagination**: `/nodes/{Id}/addresses?page[size]={pageSize}&page[num]={pageNum}`

Parametrs: `pageSize`(integer), `pageNum`(integer)

**Request body**: None

#### Response data

See [Addresses](https://github.com/COnfuchiy/SPRAVOCHNIK#addresses)

#### Example
```http request
GET /api/1.1/nodes/32/addresses HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
### Get addesses node by Id

**Method**: GET

**Request URL**: `/addresses/{Id}` 

**You can only get a address if relate node is public or owned by the current user**

Parametrs: `Id`(integer)

**Request body**: None

#### Response data

See [Addresses](https://github.com/COnfuchiy/SPRAVOCHNIK#addresses)

#### Example
```http request
GET /api/1.1/addresses/42 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Create address to node

**Method**: POST

**Request URL**: `/addresses?node[Id]={Id}` 

Parametrs: `Id`(integer)

**Request body**: 

```json
{
    "addressName": "Job", 
    "addressCountry":"Russia",  
    "addressRegion":"Moscow oblast", 
    "addressCity" :"Moscow",
    "addressStreet" :"Lenina",
    "addressHouse" :7,
    "addressEntrance" :3,
    "addressApartment" :43,
}
```
Required field: `address_name`, `address_country`, `address_city`, `address_street`, `address_house`

#### Response data

See [Addresses](https://github.com/COnfuchiy/SPRAVOCHNIK#addresses)

#### Example
```http request
POST /api/1.1/addresses?node[Id]=12 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Update address by id

**Method**: PATCH

**Request URL**: `/addresses/{id}` 

**You can only update a address if related node owned by the current user**

Parametrs: `Id`(integer)

**Request body**: 

```json
{
    "addressName": "Job", 
    "addressCountry":"Russia",  
    "addressRegion":"Moscow oblast", 
    "addressCity" :"Moscow",
    "addressStreet" :"Lenina",
    "addressHouse" :7,
    "addressEntrance" :3,
    "addressApartment" :43,
}
```

You can send any fields in any order

#### Response data

None

#### Example
```http request
PATCH /api/1.1/address/32 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***
### Delete address by id

**Method**: DELETE

**Request URL**: `/addresses/{id}` 

**You can only delete a address if related node owned by the current user**

Parametrs: `Id`(integer)

**Request body**: None

#### Response data

Empty response  

#### Example
```http request
DELETE /api/1.1/addresses/32 HTTP/1.1
Authorization: Bearer xNJBJKbB4356VBKJbbhgsegfousv94wgfuisgyufgYFyiFuyFVIUOfiyFG
Host: http://example.com
```
***