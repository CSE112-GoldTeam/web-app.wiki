# REST API Reference
The api resources are organized as followed: the resource, its methods, an example request and response if any, and a description of its parameters.
## Users (Example Resource)
### Get a user
**GET** `/api/user/:id`

**Request:**
```
N/A
```
**Response:**
```
{
  id: ObjectID("123456789"),
  name: "John Doe",
  age: 20,
  gender: "male"
}
```

***

### Create a new user
**POST** `/api/user/`

**Request:**
```
{
   name: "John Doe",
   age: 20,
   gender: "male"
}
```
**Response:**
```
{
  id: ObjectID("123456789"),
  name: "John Doe",
  age: 20,
  gender: "male"
}
```

***

### Delete a user
**DELETE** `/api/user/:id`

**Request:**
```
NA
```
**Response:**
```
NA
```