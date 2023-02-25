
<p align="center">
    <img src="https://user-images.githubusercontent.com/45130182/219900956-8ec8f945-b13d-42e3-97e1-d8b402cc93fb.png" alt="SnailPass logo" />
  </a>
</p>

## Response Types 
The server can only response with a success message and success status code or with an error message and error status code. 
There are only 3 possible error response structures, all of them described in `core.py` file by custom error handlers:
#### Validation or parsing error response structure
<code>{
    &emsp;&emsp;"message": {
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"field_name": "Validation or parsing error message",
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"another_field_name": "Another validation or parsing error message"
    &emsp;&emsp;}
}</code>

#### Ordinary error
<code>{
    &emsp;&emsp;"message": {
       &emsp;&emsp;&emsp;&emsp;"error": "Error type. Error message"
    &emsp;&emsp;}
}</code>

#### Unknown error
<code>{
    &emsp;&emsp;"message": {
       &emsp;&emsp;&emsp;&emsp;"error": "Unknown Error. Sorry, that error is on us, please contact support if this wasn't an accident"
    &emsp;&emsp;}
}</code><br><br>
**P.S** Create an issue with a description of the circumstances under which the unknown error occurred to help us fix it.

### Successful response structure
<code>{
    &emsp;&emsp;"message": {
       &emsp;&emsp;&emsp;&emsp;"success": "Successful message"
    &emsp;&emsp;}
}</code><br>

## Token authentication
Some API requests require token recieved after login procedure included in `x-access-token` header.
All the requests with required token authentication can return error messages like:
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