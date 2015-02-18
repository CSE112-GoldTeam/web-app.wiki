# REST API Reference
The api resources are organized as followed: the resource, its methods type with a uri, an example request and response if any, and a description of its parameters.
## Table of Contents
* [Business](#business)
   * [Configure a business](#configure-a-business)
* [Forms](#forms)
   * [Request a form](#request-a-form)
   * [Send form response](#send-form-response)
   * [Modify form response](#modify-form-response)

## Business
### Configure a business
**GET** `/api/business/:id`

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
{
officeID: ObjectID("1234")
}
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
| `fields` | An array of fieldObjects represented the form associated with the busniness' form | ObjectID |

###Send form response
**PUT** `/api/office/:id/formResponses/form`

**Request:**
```
{
officeID: ObjectID("1234")
}
```

**Response**
```
200(OK)
```

###Modify form response

**Update**/api/office/:id/formResponses/form

**Request:**
```
{
officeID: ObjectID("1233")
}
```

**Response:**
```
200(OK)
```