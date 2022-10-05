
### Endpoints for Person
Method | URL | Request Body (JSON) | Response | Response (JSON) | Error (e)
-- | -- | -- | -- | -- | --
POST | /api/person | person(1) without ID | Newly created person with id | person(1)  | (e2)
GET | /api/person |  | A list of all persons | \[person, person, ...\](1) |  
GET | /api/person/{id} | id: a person ID | person with given id | person(1) | (e1)
GET | /api/person/phone/{phoneNumber} | phoneNumber: A phoneNumber | person with given phoneNumber | person(1) | (e1)
GET | /api/person/city/{zipCode}/ | zipcode: zipCode of a city | List of all persons city with given zipCode | \[person, person, ... \](1) | (e1)
PUT | /api/person/{id} | Id: A person ID and a person(1) without ID | Updated person | person(1) | (e2)
DELETE | /api/person/{id} | Id: A person ID | Status 200 | | (e2)

### Endpoints for City, CityInfo and Address
Method | URL | Request Body (JSON) | Response | Response (JSON) | Error (e)
-- | -- | -- | -- | -- | --
GET    | /api/city                     |             | List of all cities | \[cityInfo, cityInfo, ... \](2) | (e1)
GET    | /api/city/{zipCode}/addresses |           | List of all addresses within a give zip code | \[address, address, ... \](4) | (e1)
POST   | /api/city                     | cityInfo    | A newly created city | cityInfo(2) | 
PUT    | /api/city/{zipCode}           | zipCode: zipCode of a city and cityInfo | A updated created city | cityInfo(2) | 
DELETE | /api/city                     | cityInfo    | Status 200 |  | 
DELETE | /api/address/{id}| AddressId: An address id | Status 200 |  | (e1)

### Endpoints for Hobby
Method | URL | Request Body (JSON) | Response | Response (JSON) | Error (e)
-- | -- | -- | -- | -- | --
POST | /api/hobby | Hobby(5) | Newly created Hobby(5) | Hobby(5)  | (e2)
GET | /api/hobby | | List of all hobbies | \[hobby, hobby, ...\](5)  | (e2)
GET | /api/hobby/count | | List of sets with name of Hobby and number of Persons | \[*name*: number, *name*: number, ...  \]  | (e1)
GET | /api/hobby/{name} | Name: name of a hobby | List of persons for a specific hobby | \[person, person, ...\] | (e1)
GET | /api/hobby/{name}/count | Name: name of a hobby | Number of people for a specific hobby | count of persons | (e1)
PUT | /api/hobby/{name} | Name: name of a hobby | updated Hobby | Hobby(5)  | (e2)
DELETE | /api/hobby/{name} | Name: name of a hobby | Status 200 | Hobby(5)  | (e2)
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

(3) CityInfo format with addresses
```
 {
    "zipCode": String,
    "city": String
    "addresses: [
      {
       "street": String,
       "floor": String,
       "door": String,
      }, ...
    ]
 }
```


(4) Address format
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

(5) Hobby
```
{
  name: String,
  description: String,
  category: String,
  type: String
}
```

## **Errors**
(e) All errors are reported using this format (with the HTTP-status code matching the number)\
{ status : statusCode, "msg": "Explains the problem" }

(e1) :{ status : 404, "msg": "No content found for this request" }\
(e2) :{ status : 400, "msg": "Field ‘xxx’ is required" } (for example, no name provided)
