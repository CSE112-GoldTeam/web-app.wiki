# REST API Reference
The api resources are organized as followed: the resource, its methods type with a uri, an example request and response if any, and a description of its parameters.
## Table of Contents
* [Business](#business)
   * [Configure a business](#configure-a-business)
* [Employee](#empolyee)
   * [View Account](#view-account)
   * [Update/Modify Account](#update-modify-account)
   * [Create Account](#create-account)
   * [Delete Account](#delete-account)
* [Forms](#forms)
   * [Request a form](#request-a-form)
   * [Send form response](#send-form-response)
   * [Modify form response](#modify-form-response)
* [Confirmation](#confirmation)
   * [Retrieve Appointment Information](#retrieve-appointment-information)
   * [Confirm Appointment](#confirm-appointment)
   * [Reject Appointment](#reject-appointment)

## Business
### Configure a business
**GET** `/api/office/:id`

**Request:**
```
N/A
```
**Response:**
```
{  
}
```
**Parameters:**

| Name     | Description                            | Type     |
| -------- | -------------------------------------- | -------- |
| `var`    | description here                       | type     |


##Forms
###Request a form
**GET** `/api/office/:bid/form/`

**Request:**
```
N/A
```

**Response**
```
{
   fields: [fieldObject]
}
```

**Parameters:**

| Name     | Description                            | Type     |
| -------- | -------------------------------------- | -------- |
| `fields` | An array of fieldObjects represented the form associated with the business' form | ObjectID |

***

###Send form response
**POST** `/api/office/:id/formResponses/form`

**Request:**
```
{    
    answers: [
        {
            label: "Name",
            response: "John Doe"
        },
        {
            label: "Gender",
            response: "Female"
        },
        {
            label: "Email",
            response: "john.doe@example.com"
        },
        {
            label: "Favorite Color",
            response: "Blue"
        }
    ]
}
```
**Response**
```
200(OK)
```
| Name     | Description                            | Type     |
| -------- | -------------------------------------- | -------- |
| `employee` | Employee ID | ObjectId |
| `appointment` | Appointment ID | ObjectId |

***

###Modify form response

**PUT** `/api/office/:id/formResponses/form`

**Request:**
```
{
    employee: ObjectId("9585938934"),
    appointment: ObjectId("438398498294"),
    answers: [
        {
            label: "Name",
            response: "John Doe The Great"
        }
    ]
}
```

**Response:**
```
200(OK)
{
    employee: ObjectId("9585938934"),
    appointment: ObjectId("438398498294"),
    answers: [
        {
            label: "Name",
            response: "John Doe The Great"
        },
        {
            label: "Gender",
            response: "Female"
        },
        {
            label: "Email",
            response: "john.doe@example.com"
        },
        {
            label: "Favorite Color",
            response: "Blue"
        }
    ]
}
```

| Name     | Description                            | Type     |
| -------- | -------------------------------------- | -------- |
| `var` | | |


##Confirmation
###Retrieve Appointment Information
**GET** `/api/office/appointment/:id/`

**Request:**
```
N/A
```

**Response**
```
{
   appointment
}
```

**Parameters:**

| Name     | Description                            | Type     |
| -------- | -------------------------------------- | -------- |
| `appointment` | Appointment ID | ObjectID |

***

###Confirm appointment
**POST** `/api/office/appointment/:id/`

**Request:**
```
{    
    answers: [
        {
            label: "Yes",
            response: "Yes"
        },
        {
            label: "No",
            response: "No"
        },
    ]
}
```
**Response**
```
200(OK)
```
| Name     | Description                            | Type     |
| -------- | -------------------------------------- | -------- |
| `appointment` | Appointment ID | ObjectId |

***

###Reject Appointment

**PUT** `/api/office/:id/formResponses/form`

**Request:**
```
{    
    answers: [
        {
            label: "Yes",
            response: "Yes"
        },
        {
            label: "No",
            response: "No"
        },
    ]
}
```
**Response**
```
200(OK)
```

| Name     | Description                            | Type     |
| -------- | -------------------------------------- | -------- |
| `appointment` | Appointment ID | ObjectId |