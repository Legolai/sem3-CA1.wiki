

Method | URL | Request Body (JSON) | Response (JSON) | Error (e)
-- | -- | -- | -- | --
GET | /api/persons |   | \[person, person, ...\] |  
GET | /api/persons/{id} | Id: A person ID | person | (e1)
POST | /api/persons | person(1) without id | person  | (e2)
PUT | /api/persons/{id} | Id: A person ID | person  | (e2)
GET | /api/persons/phone/{phoneNumber} | PhoneNumber: A PhoneNumber | person | (e1)
GET | /api/persons/city | cityInfo(2) | \[person, person, ...\]  | (e1)
GET | /api/persons/hobby/{hobbyId} | HobbyId: A hobby id |  \[person, person, ...\] | (e1)
GET | /api/persons/hobby/{hobbyId}/count | HobbyId: A hobby id | count of persons | (e1)
GET | /api/cities | | \[cityInfo, cityInfo, ... \](2) | (e1)
DELETE | /api/address/{id}| AddressID: An address id | ok (200) | (e1)

## **Request Body and Response Formats**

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

(2) CityInfo format
```
 {
    "cityName": String,
    "zipcode": String
 }
```

## **Errors**
(e) All errors are reported using this format (with the HTTP-status code matching the number)\
{ status : statusCode, "msg": "Explains the problem" }

(e1) :{ status : 404, "msg": "No content found for this request" }\
(e2) :{ status : 400, "msg": "Field ‘xxx’ is required" } (for example, no name provided)
