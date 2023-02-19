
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
    **Content:** `{ "message": "User 'user@email.com' created successfully" }`<br />