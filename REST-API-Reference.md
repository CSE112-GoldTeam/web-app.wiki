# REST API Reference
This reference organizes resources with their respective Method type and URI along with an example JSON response and/or request as well as a description of its parameters. The Resource URIs are relative to the URI https://robobetty.com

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

### Delete a new user
**DELETE** `/api/user/:id`

**Request:**
```
NA
```
**Response:**
```
NA
```