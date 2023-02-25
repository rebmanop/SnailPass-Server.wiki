
<p align="center">
    <img src="https://user-images.githubusercontent.com/45130182/219900956-8ec8f945-b13d-42e3-97e1-d8b402cc93fb.png" alt="SnailPass logo" />
  </a>
</p>

## Response Types 
The server can only response with a success message and success status code or with an error message and error status code. 
There are only 3 possible error response structures, which are all described in `core.py` file by custom error handlers.
### Validation or parsing error response structure
<code>{
    &emsp;&emsp;"message": {
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"field_name": "Validation or parsing error message",
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"another_field_name": "Another validation or parsing error message"
    &emsp;&emsp;}
}</code>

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