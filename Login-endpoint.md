## General info about the endpoint 

This endpoint allows a user to log in and receive a session token if authentication is successful.

## Request
This endpoint only accepts `GET` requests.

## Request Headers
This endpoint does not require any special headers.

## Request Body
This endpoint does not require a request body.

## Authentication
This endpoint requires **basic authentication** with the user's email as the username and hashed master password as the password.

## Response
If authentication is successful, this endpoint returns a session token in the response body.

### Success Response
Status Code: `200`<br>
Response Body:<br>
<code>{
  &emsp;&emsp;"token": <session_token>
}

### Error Response
Status Code: `401`<br>
Response Body:<br>
<code>{
     &emsp;&emsp;"message": {
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"error": "Authentication Error. Authentication info missing or it's incomplete"
     &emsp;&emsp;}
}</code><br>
OR<br>
<code>{
     &emsp;&emsp;"message": {
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"error": "Authentication Error. Incorrect credentials"
     &emsp;&emsp;}
}</code><br>
OR<br>
Status Code: `403`<br>
Response Body:<br>
<code>{
     &emsp;&emsp;"message": {
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"error": "Access Denied. Email isn't confirmed. Resending email confirmation letter..."
     &emsp;&emsp;}
}</code><br>


### Error Codes
This endpoint can return the following error codes:<br>

`401`: Authentication error. The user's authentication info is missing or incomplete, or the credentials are incorrect.<br>
`403`: Access Denied. Email isn't confirmed. Resending email confirmation letter...