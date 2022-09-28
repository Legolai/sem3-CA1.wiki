

Method | URL | Request Body (JSON) | Response (JSON) | Error (e)
-- | -- | -- | -- | --
GET | /api/people |   | \[person, person, ...\] |  
GET | /api/people/{id} | Id: A person ID | person | (e1)
POST | /api/people | user(1) without id | person  | (e2)
GET | /api/people/phone/{phoneNumber} | PhoneNumber: A PhoneNumber | person | (e1)
GET | /api/people/city | city(2) | \[person, person, ...\]  | (e1)
GET | /api/people/hobby/{hobbyId} | HobbyId: A hobby id |  \[person, person, ...\] | (e1)
GET | /api/people/hobby/{hobbyId}/count | HobbyId: A hobby id | count of people | (e1)

## **Request Body and Response Formats**

### Request Body
(1) Person format (don’t provide ID, for POST)
```
{
  "firstName": String,
  "lastName": String
  "email": String (email)
  "phone": [{
    "number": String,
    "description": String
  }, ...],
  "address": {
    "street": String,
    "additionalInfo": String,
    "cityInfo": {
      "city": String,
      "zipCode": number
    }
  }
}
```

(2) City format
```
 {
    "cityName": String,
    "zipcode": String
 }
```

###  Response Format

## **Errors**
(e) All errors are reported using this format (with the HTTP-status code matching the number)\
{ status : statusCode, "msg": "Explains the problem" }

(e1) :{ status : 404, "msg": "No content found for this request" }\
(e2) :{ status : 400, "msg": "Field ‘xxx’ is required" } (for example, no name provided)
