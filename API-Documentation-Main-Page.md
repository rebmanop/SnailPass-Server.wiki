
<p align="center">
  <img src="https://user-images.githubusercontent.com/45130182/223817450-925448be-83a0-4ca9-9a09-d92caeacf606.svg" width=50% height=50%>
</p>


## Response types 
The server can only reply with a success message and success status code or with an error message and error status code. 
There are only 3 possible error response structures, all of them described in `core.py` file by custom error handlers:
#### Validation or parsing error response structure
<code>{
    &emsp;&emsp;"message": {
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"field_name": "Validation or parsing error message",
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"another_field_name": "Another validation or parsing error message"
    &emsp;&emsp;}
}</code>

#### Ordinary error response structure
<code>{
    &emsp;&emsp;"message": {
       &emsp;&emsp;&emsp;&emsp;"error": "Error type. Error message"
    &emsp;&emsp;}
}</code>

#### Unknown error response structure
<code>{
    &emsp;&emsp;"message": {
       &emsp;&emsp;&emsp;&emsp;"error": "Unknown Error. Sorry, that error is on us, please contact support if this wasn't an accident"
    &emsp;&emsp;}
}</code><br><br>
**P.S** Create an issue with a description of the circumstances under which the unknown error occurred to help us fix it.

### Successful response structure
<code>{
    &emsp;&emsp;"message": {
       &emsp;&emsp;&emsp;&emsp;"success": "Message"
    &emsp;&emsp;}
}</code><br>

## Token authentication
Some API requests require token recieved after login procedure, the token should be included in `x-access-token` header.
#### Token authentication error responses
HTTP Status Code | Response Body
-- | --
400  | <code>{ "message": {"error": "Missing Request Header. Token is missing in x-access-token header" }}
401  | <code>{ "message": { "error": "Authentication Error. Token already expired" }}
404  | <code>{ "message": { "error": "Resource Already Exists. Current user does not exist" }}
401  | <code>{ "message": { "error": "Authentication Error. Token is invalid" }}

## Encrypted parameters
Some request body parameters should be in encrypted form. You can check it in specific endpoint's request structure section, the parameter will be marked as "encrypted". So if parameter has the marker, you should provide it's value in the following format:
`IV:Data`.

## Endpoint documentation
- [Login endpoint](https://github.com/rebmanop/SnailPass-Server/wiki/Login-endpoint)
- [Users endpoint](https://github.com/rebmanop/SnailPass-Server/wiki/Users-endpoint)
- [Records endpoint](https://github.com/rebmanop/SnailPass-Server/wiki/Records-endpoint)
- [Notes endpoint](https://github.com/rebmanop/SnailPass-Server/wiki/Notes-endpoint)
- [Additional Fields endpoint](https://github.com/rebmanop/SnailPass-Server/wiki/Additional-Fields-endpoint)

<!-- start social media -->
<tr>
  <td align="center" bgcolor="#e9ecef">
    <!--[if (gte mso 9)|(IE)]>
    <table align="center" border="0" cellpadding="0" cellspacing="0" width="600">
    <tr>
    <td align="center" valign="top" width="600">
    <![endif]-->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="max-width: 600px;">
      <tr>
        <td align="center" style="padding: 0 24px 36px 24px;">
          <a href="https://snailpass.corp@gmail.com" target="_blank">
            <img src="https://user-images.githubusercontent.com/45130182/226408402-1bc596a5-851e-4b71-8fb1-bf0fa41f9749.png" width="32" height="32" alt="SnailPass email" style="display: inline-block; margin-right: 10px;">
          </a>
          <a href="https://github.com/rebmanop/SnailPass-Server" target="_blank">
            <img src="https://user-images.githubusercontent.com/45130182/226408938-9b19932d-43cd-47d8-a02e-b9ec179ee51f.png" width="32" height="32" alt="SnailPass-Server" style="display: inline-block; margin-right: 10px;">
          </a>
          <a href="https://github.com/badlocale/SnailPass-Desktop-Client" target="_blank">
            <img src="https://user-images.githubusercontent.com/45130182/226407058-1e1e7741-2140-4b6f-8f06-34bed6cccdeb.png" width="32" height="32" alt="SnailPass-Windows-Clent" style="display: inline-block; margin-right: 10px;">
          </a>
          <a href="https://github.com/IlyaYDen/SnailPass-Android-Client" target="_blank">
            <img src="https://user-images.githubusercontent.com/45130182/226409429-0ce4d51c-bd5b-4a06-b538-d89522429b5a.png" width="32" height="32" alt="SnailPass-Android-Clent" style="display: inline-block;">
          </a>
        </td>
      </tr>
    </table>
    <!--[if (gte mso 9)|(IE)]>
    </td>
    </tr>
    </table>
    <![endif]-->
  </td>
</tr>
<!-- end social media -->