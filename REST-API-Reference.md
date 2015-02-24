# REST API Reference [DEPRECATED]
###See the new api docs [here](http://alexhgian.github.io/cse112-dynamic-rest-documenter/)!

The api resources are organized as followed: the resource, its methods type with a uri, an example request and response if any, and a description of its parameters.
## Table of Contents
* [Business](#business)
   * [View Business Configuration](#view-business-configuration)
   * [Update/Modify Business Configuration](#updatemodify-business-configuration)
   * [Sign-up Business (NOT FOR MOBILE)](#sign-up-business)
* [Employee](#empolyee)
   * [View Account](#view-account)
   * [Update/Modify Account](#update-modify-account)
   * [Create Account](#create-account)
   * [Delete Account](#delete-account)
* [Check-in](#checkin)
   * [Submit Confirmation Code](#submit-confirmation-code)
   * [Submit Identifying Details](#submit-identifying-details)
   * [Confirm Identity](#confirm-identity)
   * [Sign Disclosure Agreements](#sign-disclosure)
* [Forms](#forms)
   * [Request a form](#request-a-form)
   * [Send form response](#send-form-response)
   * [Modify form response](#modify-form-response)
* [Confirmation](#confirmation)
   * [Retrieve Appointment Information](#retrieve-appointment-information)
   * [Confirm Appointment](#confirm-appointment)
   * [Reject Appointment](#reject-appointment)

## Business
### View Business Configuration
```HTTP
GET /api/office/:id/config
```

**Request:**
```
N/A
```
**Response:**
```
200(OK)
```
***
### Update/Modify Business Configuration
```HTTP
PUT /api/office/:id/config
```

**Request:**
```Javascript
{    
    fields: [
        {
            companyName:"GoldTeam",
            username: "Golds",
            password: "hello123",
            email: "johndoe@johndoe.com",
            phone: "934-034-3494",
            logo: "/path/.jpg",
            walkins: true
        }
    ]
}
```
**Parameters:**

| Name             | Description                                    | Type     |
| -----------------| ---------------------------------------------- | -------- |
| `companyName`    | Name of the company                            | string   |
| `username`       | Username for the business                      | string   |
| `password`       | Password for login                             | string   |
| `email`          | Email of the company                           | string   |
| `phone`          | Phone number to connect                        | string   |
| `logo`           | Logo of the company a path to the image        | string   |
| `walkins`        | Are walkins allowed                            | Boolean  |

***
### Sign-up Business
```HTTP
POST /api/office/
```

**Request:**
```
{    
    fields: [
        {
            companyName:"GoldTeam",
            username: "Golds",
            password: "hello123",
            email: "johndoe@johndoe.com",
            phone: "934-034-3494",
            logo: "/path/.jpg",
            walkins: true
        }
    ]
}
```
**Parameters:**

| Name             | Description                                    | Type     |
| -----------------| ---------------------------------------------- | -------- |
| `companyName`    | Name of the company                            | string   |
| `username`       | Username for the business                      | string   |
| `password`       | Password for login                             | string   |
| `email`          | Email of the company                           | string   |
| `phone`          | Phone number to connect                        | string   |
| `logo`           | Logo of the company a path to the image        | string   |
| `walkins`        | Are walkins allowed                            | Boolean  |

##  Employee Account Management
### View Account
```HTTP
GET /api/office/:id
```

**Request:**
```
N/A
```
**Response:**
```
200(OK)
```

***
### Update/Modify Account
```HTTP
PUT /api/office/:id
```

**Request:**
```
{   
    fields: [
        {
            email: "johndoe@johndoe.com",
            fname: "John",
            lname: "Doe",
            password: "hello123",
            registerToken: "jd-123"

        }
    ]
}
```



**Response:**
```
200(OK)
```

**Parameters:**

| Name     | Description                            | Type     |
| -------- | -------------------------------------- | -------- |
| `email`    | User's email                       | String     |
| `fname`   | (optional) User's first name                      | String   |
| `lname`   | (optional) User's last name                       | String   |
| `password`| User's password                        | String   |
| `registerToken`| (optional) When a business first adds an employee a token is generated for them. They're sent a link with this token attached to it. |String|


***
### Create Account
```HTTP
POST /api/office/:id
```

**Request:**
```
{    
    fields: [
        {
            email: "johndoe@johndoe.com",
            fname: "John",
            lname: "Doe",
            password: "hello123",
            registerToken: "jd-123"

        }
    ]
}
```

**Response:**
```
201(CREATED)
```

**Parameters:**

| Name     | Description                            | Type     |
| -------- | -------------------------------------- | -------- |
| `email`    | User's email                       | String     |
| `fname`   | (optional) User's first name                      | String   |
| `lname`   | (optional) User's last name                       | String   |
| `password`| User's password                        | String   |
| `registerToken`| (optional) When a business first adds an employee a token is generated for them. They're sent a link with this token attached to it. |String|

***
### Delete Account
```HTTP
DELETE /api/office/:id
```

**Request:**
```
N/A
```
**Response:**
```
200(OK)
```

##Forms
###Request a form
```HTTP
GET /api/office/:bid/form/
```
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
```HTTP
POST /api/office/:id/formResponses/form
```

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
| `id` | Appointment ID | ObjectId |

***

###Modify form response
```HTTP
PUT /api/office/:id/formResponses/form
```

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
| `employee` | Employee ID | ObjectId |
| `id` | Appointment ID | ObjectId |


##Confirmation
###Retrieve Appointment Information
```HTTP
GET /api/office/appointment/:id/
```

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
```HTTP
POST /api/office/appointment/:id/
```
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
```HTTP
PUT /api/office/:id/formResponses/form
```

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

## Check-In
### Submit Confirmation code
```HTTP
GET /api/office/appointments/:conf_code
```

**Request:**
```
/api/office/appointments/:conf_code
```
**Response:**
```
200(OK)
```
***
### Submit Identifying Details
```HTTP
GET /api/office/appointments?fname={fname}&lname={lname}
```

**Request:**
```
business: ObjectId("9585938934"),
    fields: [
        {
            fname:"John",
            lname:"Doe",
            dob: "05/13/1965",
        }
    ]
}
```
**Response:**
```
{
   fileds : [fieldObjects]
}
```
***
###Confirm Identity
```HTTP
GET /api/office/form/:id
```

**Request:**
```
/api/office/form/:id
```
**Response**
```
200(OK)
```
***
### Sign Disclosure Agreements
```HTTP
PUT /api/office/appointments/:id/signature
```

**Request:**
```
business: ObjectId("9585938934"),
    fields: [
        {
            fname:"John",
            lname:"Doe",
            date: "05/13/1965",
        }
    ]
}
```
**Response**
```
200(OK)
```
***