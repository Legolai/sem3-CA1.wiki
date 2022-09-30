

Method | URL | Request Body (JSON) | Response (JSON) | Error (e)
-- | -- | -- | -- | --
GET | /api/person |   | \[person, person, ...\] |  
GET | /api/person/{id} | Id: A person ID | person | (e1)
POST | /api/person | person(1) without id | person  | (e2)
PUT | /api/person/{id} | Id: A person ID | person  | (e2)
GET | /api/person/phone/{phoneNumber} | PhoneNumber: A PhoneNumber | person | (e1)
GET | /api/person/city | cityInfo(2) | \[person, person, ...\]  | (e1)
GET | /api/person/hobby/{hobbyId} | HobbyId: A hobby id |  \[person, person, ...\] | (e1)
GET | /api/person/hobby/{hobbyId}/count | HobbyId: A hobby id | count of persons | (e1)
GET | /api/city | | \[cityInfo, cityInfo, ... \](2) | (e1)
DELETE | /api/address/{id}| AddressId: An address id |  | (e1)

## **Request Body and Response Formats**

(1) Person format (don’t provide ID, for POST)
```
{
  "email": String (email),
  "firstName": String,
  "lastName": String,
  "phone": [{
    "number": String,
    "description": String
  }, ...],
  "address": {
    "street": String,
    "floor": String,
    "door": String,
    "cityInfo": {
      "zipCode": String,
      "city": String
    }
  }
}
```

(2) CityInfo format
```
 {
    "zipCode": String,
    "city": String
 }
```

(3) Address format
```
 {
    "street": String,
    "floor": String,
    "door": String,
    "cityInfo": {
      "zipCode": String,
      "city": String
    }
 }
```

## **Errors**
(e) All errors are reported using this format (with the HTTP-status code matching the number)\
{ status : statusCode, "msg": "Explains the problem" }

(e1) :{ status : 404, "msg": "No content found for this request" }\
(e2) :{ status : 400, "msg": "Field ‘xxx’ is required" } (for example, no name provided)
