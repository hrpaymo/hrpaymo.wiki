For all apis: TODO: Figure out what authentication keys will be sent with all requests per Passport authentication strategy.
----
* **Usernames Endpoint**
----
* **URL**
   /usernames
* **Method:**
   `GET`
*  **URL Params**
   None. 
* **Data Params**
     **Required:**
     `userId=[number]`
* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ usernames : [username1, username2] }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Improper format." }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

`todo`

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

----
* **Signup Endpoint**
----
* **URL**
   /signup
* **Method:**
   `POST`
*  **URL Params**
   None. 
* **Data Params**
<_If making a post request, what should the body payload look like? URL Params rules apply here too._>
  **Required:**
`username=[string]`
`password=[string]`(in plain text for MVP)
`firstName=[string]`
`lastName=[string]`
`email=[string]`
`phone=[string]`
  **Optional:**
`avatarUrl=[string]`
 
* **Success Response:**

  * **Code:** 201 <br />
    **Content:** `{ userid : 1234 }`
 
* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Username must be unique." }` | `{ error : "Email must be unique." }` |`{ error : "Phone number must be unique." }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Improper format." }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

`todo`

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 



----
* **Login Endpoint**
----
* **URL**
   /login
* **Method:**
   `GET`
*  **URL Params**
   None. 
* **Data Params**
<_If making a post request, what should the body payload look like? URL Params rules apply here too._>
  **Required:**
`username=[string]`
`password=[string]`(in plain text for MVP)
 
* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ userid : 1234 }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Invalid password" }` | `{ error : "Invalid user." }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Improper format." }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

`todo`

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 


----
**Pay Endpoint**
----
  <_Additional information about your API call. Try to use verbs that match both request type (fetching vs modifying) and plurality (one vs multiple)._>

* **URL**
   /pay
* **Method:**
  
   `POST`
  
*  **URL Params**
   None. 

* **Data Params**

  <_If making a post request, what should the body payload look like? URL Params rules apply here too._>

   **Required:**
 
   `payerId=[number]`
   `payeeUsername=[string]`
   `amount=[number]`

   **Optional:**
   `note=[string]` -client should restrict to X characters [TODO: match venmo]. Field must be properly escaped.

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** `{ balance : 12.34 }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Insufficient funds." }` | `{ error : "Invalid payee username." }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Improper format." }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

`todo`

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 
----
**Profile Endpoint**
----
  <_Additional information about your API call. Try to use verbs that match both request type (fetching vs modifying) and plurality (one vs multiple)._>

* **URL**
   /profile

* **Method:**
  
   `GET` 

   note: when profile updates allowed, consider `PUT` 
  
*  **URL Params**
   `userId=[number]` 

* **Data Params**

  None.

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ userId='12345', avatarUrl: 'https://...' , balance : 12.34, firstName: 'John', lastName: 'Smith', username: 'johnny-dog'}`
 
   TODO: Find the best way to send images to the front-end. 

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No user" }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

`todo`

* **Notes:**

  - Discussion of strategy around including the balance as part of the profile endpoint and/or a separate broken-out endpoint for more-frequent polling. 

----
**Balance Endpoint**
----
  <_Additional information about your API call. Try to use verbs that match both request type (fetching vs modifying) and plurality (one vs multiple)._>

* **URL**
   /balance
* **Method:**
  
   `GET` 
 
*  **URL Params**
   `userId=[number]` 

* **Data Params**
  None.

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ balance : 12.34, userId='12345'}`
 
 TODO: Find the best way to send images to the front-end. 

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 500 SERVER ERROR <br />
    **Content:** `{ error : "server error" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "user not found" }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

_todo_

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 
----
** Global Feed Endpoint **
----
  <_Additional information about your API call. Try to use verbs that match both request type (fetching vs modifying) and plurality (one vs multiple)._>

* **URL**
   /feed/global
* **Method:**
  
   `GET` 
 
*  **URL Params**
* **Data Params**
   {limit: 25} - default is 25

  TODO Later: Spec out handling pagination

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ balance : 12.34, userId='12345'}`
 
 TODO: Find the best way to send images to the front-end. 

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  * **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** `{ error :"server error" }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

`todo`

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 
----
** User Feed Endpoint **
----
  <_Additional information about your API call. Try to use verbs that match both request type (fetching vs modifying) and plurality (one vs multiple)._>

* **URL**
   /feed/user
* **Method:**
   `GET` 
*  **URL Params**

   {userId: '12435'}

* **Data Params**

   {limit: 25} - default is 25

  TODO Later: Spec out handling pagination

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ balance : 12.34, userId='12345'}`
 
 TODO: Find the best way to send images to the front-end. 

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  * **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** `{ error :"server error" }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

`todo`

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 