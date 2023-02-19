Welcome to the SnailPass-Server wiki!

All requests with required token authentication can return error messages like:
  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ "message": "Token is missing" }`
    
    OR
   
  * **Code:** 401 UNAUTHORIZED <br />
     **Content:** `{ "message": "Token is invalid" }`
    
    OR
  
  * **Code:** 401 UNAUTHORIZED <br />
     **Content:** `{'message': 'Token already expired'}`

     
 All admin only requests can return error messages like:
 
   * **Code:** 403 FORBIDDEN <br />
     **Content:** `{ "message": "Admin only function" }`