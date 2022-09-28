

Method | URL | Request Body (JSON) | Response (JSON) | Error (e)
-- | -- | -- | -- | --
GET | /api/users |   | \[user, user, ...\] |  
GET | /api/users/{id} | Id: A user ID | user | (e1)
POST | /api/users | user(1) without id | user  | (e2)
GET | /api/users/phone/{phoneNumber} | PhoneNumber: A user PhoneNumber | user | (e1)
GET | /api/users/city | city(2) | \[user, user, ...\]  | (e1)
GET | /api/users/hobby/{hobbyId} | HobbyId: A hobby id |  \[user, user, ...\] | (e1)
GET | /api/users/hobby/{hobbyId}/count | HobbyId: A hobby id | number | (e1)

## **Request Body and Response Formats**

### Request Body
(1) User format (don’t provide ID, for POST)
```
 {
    "age": Number,
    "name": String,
    "gender": String [“male” | “Female”],
    "email": String (email)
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
