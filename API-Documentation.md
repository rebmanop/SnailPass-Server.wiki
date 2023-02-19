
All requests with required token authentication can return error messages like:
  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{"message": {
        "error": "Missing Request Header. Token is missing in x-access-token header"
    }}`
    
    OR
   
  * **Code:** 401 UNAUTHORIZED <br />
     **Content:** `{"message": {
        "error": "Authentication Error. Token is invalid"
    }}`
    
    OR
  
  * **Code:** 401 UNAUTHORIZED <br />
         **Content:** `{"message": {
        "error": "Authentication Error. Token already expired"
    }}`

 OR
  
  * **Code:** 404 NOT FOUND <br />
         **Content:** `{"message": {
        "error": "Resource Not Found. Current user does not exist"
    }}`

    

**Add user**
--
  Creates new user (sign up procedure)

* **URL**

  /users

* **Method:**

  `POST`

* **Data Params**

  **Required:**
 
   `"id": "[string]"` `"email": "[string]"` `"master_password_hash": "[string]"`

   **Optional:**
 
   `"hint": "[string]"`

* **Success Response:**

  * **Code:** 201 CREATED <br />
    `{"message": {
        "success": "User created successfully 5d536854-e9d8-471e-b55f-230bc92bfcfsm"
    }}`
  
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
        `{"message": {
        "email": "This JSON body argument is missing at all or it's value is null"
    }}`<br />
    **Note:** instead of email can be any required data argument

  OR
  * **Code:** 400 BAD REQUEST <br />
        `{
    "message": {
        "email": "This JSON body argument is an empty string"}}`<br />
**Note:** instead of email can be any required data argument
    
  OR

  * **Code:** 409 CONFLICT <br />
    **Content:** `{
    "message": {"error": "Resource Already Exists. User with id 5d536854-e9d8-471e-b55f-230bc92bfcfsm already exists"}}` <br />
OR

  * **Code:** 409 CONFLICT <br />
    **Content:** `{
    "message": {
        "error": "Resource Already Exists. User with this email already exists"
    }
}` <br />
    
    
    
**Login**
--
 Returns authentication token if received (basic auth) credentials are correct

* **URL**

  /login

* **Method:**

  `GET`
  
* **Basic Auth**

  **Required:**

   `username=[email]`
   `password=[master_password_hash]`

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** `{ "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...etc" }`<br />
 
* **Error Response:**

  * **Code:** 401UNAUTHORIZED <br />
    **Content:** `{
    "message": {
        "error": "Authentication Error. Authentication info missing or it's incomplete"
    }
}` <br />
    
  OR
  
  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{
    "message": {
        "error": "Authentication Error. Incorrect credentials"
    }
}`
        
    
**Add record**
--
  Creates new record (authentication token required)

* **URL**

  /records

* **Method:**

  `POST`
  
* **Headers**

  **Required:**
 
   `"x-access-token": "[string]"` - token recieved after login procedure

* **Data Params**

  **Required:**
 
   `"id": "[string]"` `"name": "[string]"` `"login": "[string]"` `"password": "[string]"` `"is_favorite": "[bool]"` `"is_deleted": "[bool]"`

* **Success Response:**

  * **Code:** 201 CREATED <br />
    **Content:** `{
    "message": {
        "success": "Record 35221759-ecxd-4957-8dbx-9135b31f37g1vbq created"
    }
}`<br />
  
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{
    "message": {
        "name": "This JSON body argument is missing at all or it's value is null"
    }
}` <br />
    **Note:** instead of name can be any required data param

  OR
* **Code:** 400 BAD REQUEST <br />
    **Content:** `{
    "message": {
        "login": "This JSON body argument is in wrong format. Correct format is IV:Data",
        "name": "This JSON body argument is an empty string"
    }
}` <br />
    **Note:** instead of name and login can be any required data param

  OR


  * **Code:** 409 CONFLICT <br />
    **Content:** `{
    "message": {
        "error": "Resource Already Exists. Record with id 35221759-ecxd-4957-8dbx-9135b31f37g1vbq already exists"
    }
}` <br />
    
    
**Edit record**
--
  Changes fields of an existing record

* **URL**

  /records

* **Method:**

  `PATCH`
  
* **Headers**

  **Required:**
 
   `"x-access-token": "[string]"` - token recieved after login procedure

* **Data Params**

  **Required:**
 
   `"id": "[string]"`
   
   **Optional:**
   
   `"name": "[string]"` `"login": "[string]"` `"encrypted_password": "[string]"`

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** `{"message": "Changes for the record '2d536854-3333-471e-2222-230bc92bfc19' were successfully made"}`<br />
  
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{"message": "Changes for the record '2d536854-3333-471e-2222-230bc92bfc19' weren't made because request body is empty"}` <br />

  OR

  * **Code:** 403 FORBIDDEN <br />
    **Content:** `{"message": "You dont have access rights to edit this record"}` <br />
    
  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{"message": "Record with id '2d536854-3333-471e-2222-230bc92bfc19' doesn't exist "}` <br />
    

**Delete record**
--
 Deletes record based (authentication token required)

* **URL**

  /records

* **Method:**

  `DELETE`
  
* **Headers**

  **Required:**
 
   `"x-access-token": "[string]"` - token recieved after login procedure
  
* **Data Params**

  **Required:**
 
  `"id": "[string]"`

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** `{ "message": "Record 'Google' deleted successfully (user = 'user@email.com')" }`<br />
 
* **Error Response:**
  
  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ "message": "Record with that id doesn't exist" }`
    
  OR
  
   * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ "message": { "id": "Record id is missing" }}` <br />
    
  OR
  
  * **Code:** 403 FORBIDDEN <br />
    **Content:** `{ "message": "You dont have access rights to delete this record" }`
    
    
**Get user records**
--
 Returns with json with records of a user (authentication token required)

* **URL**

  /records

* **Method:**

  `GET`
  
* **Headers**

  **Required:**
 
   `"x-access-token": "[string]"` - token recieved after login procedure

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** `[
    {
        "id": "25221759-ecxd-4957-8dbx-9135b31f37s6",
        "name": "Netflix",
        "login": "drakon@gmail.com",
        "encrypted_password": "cvlzjlkajdfa",
        "user_id": "7c536854-i9d8-302a-b55j-123bc92k471e",
        "is_favorite": false,
        "is_deleted": false,
        "creation_time": "Thu, 24 Nov 2022 20:41:06 -0000",
        "update_time": "Thu, 24 Nov 2022 20:41:06 -0000",
        "nonce": "p522asd57-e641-4957-8dbc-2675b31f376o"
    },
    { etc...}]`

 
* **Error Response:**
  
  * **Code:** 404 NOT FOUND <br />
    **Content:** `{"message": "User 'user@email.com' has no records"}`
    
    
**Get current user**
--
 Returns json with current user (authentication token required)

* **URL**

  /users

* **Method:**

  `GET`
  
* **Headers**

  **Required:**
 
   `"x-access-token": "[string]"` - token recieved after login procedure

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** `{     {
        "id": "2d536854-e9d8-471e-b55f-230bc92bfc19",
        "email": "rebmanop@email.com",
        "is_admin": true
    },...etc }`  <br />
 
* **Error Response:**
  
  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ message": "Current user wasn't found in the database" }`