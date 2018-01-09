##Sign-up and Login
TODO after authentication strategy complete

## Pay

* URL : /users or /users/:id or /users?id=:id
* Method : GET | POST | DELETE | PUT
* URL Params :  Required: id=[integer] OR Optional: photo_id=[alphanumeric]
* Data Params : { u : { email : [string], name : [string], current_password : [alphanumeric] password : [alphanumeric], password_confirmation : [alphanumeric] } }
* Response Codes: Success (200 OK), Bad Request (400), Unauthorized (401)