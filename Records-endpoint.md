
## General info about the endpoint 
The *Records* endpoint enables users to manage their records. Users can perform the following operations:


HTTP Method  | Description
-- |  --
POST  | Create a new record
PUT  | Edit an existing record
DELETE  | Delete a record
GET  | Get all records for the current user

### Authentication
This endpoint requires authentication, token recieved after login procedure included in `x-access-token` header.

### Request/Response
The API accepts and returns JSON. The request and response for each operation is described below.

## Create a new record
<code>POST /records<br>

#### Request (JSON Body)
Parameter | Type | Required | Nullable | Encrypted | Description
-- | -- | -- | -- | -- | --
id | string | Yes | No | No | The ID of the new record
name | string | Yes | No | Yes | The name associated with the new record
login | string | Yes | No | Yes | The login for the new record
password | string | Yes | No | Yes | The password for the new record
is_favorite | boolean | Yes | No | No | Whether or not the new record is a favorite
is_deleted | boolean | Yes | No | No | Whether or not the new record has been deleted

#### Response 
HTTP Status Code | Response Body
-- | --
201  | <code>{<br> "message": { "success":  "Record <record_id> created" } }
409  | <code>{ "message": { "error": "Resource Already Exists. Record with id <record_id> already exists" } }
400  | <code>{ "message": { "name": "This JSON body argument is missing at all or it's value is null" } }
400  | <code>{"message": { "login": "This JSON body argument is in wrong format. Correct format is IV:Data", "name": "This JSON body argument is an empty string"} }


## Edit an existing record
<code>PUT /records<br>

#### Request (JSON Body)
Parameter | Type | Required | Nullable | Encrypted | Description
-- | -- | -- | -- | -- | --
id | string | Yes | No | No | The ID of the existing record
name | string | Yes | No | Yes | The name associated with the existing record
login | string | Yes | No | Yes | The login for the existing record
password | string | Yes | No | Yes | The password for the existing record
is_favorite | boolean | Yes | No | No | Whether or not the existing record is a favorite
is_deleted | boolean | Yes | No | No | Whether or not the existing record has been deleted

#### Response 
HTTP Status Code | Response Body
-- | --
200  | <code>{<br> "message": { "success":  "Record <record_id> changed successfully" } }
404  | <code>{ "message": { "error": "Resource Not Found. Record with id <record_id> doesn't exist" } }
403  | <code>{ "message": { "error": "Access Denied. Record <record_id> doesn't belong to the current user <user_id>" } }
400  | <code>{ "message": { "name": "This JSON body argument is missing at all or it's value is null" } }
400  | <code>{"message": { "login": "This JSON body argument is in wrong format. Correct format is IV:Data", "name": "This JSON body argument is an empty string"} }


## Delete a record
<code>DELETE /records?id=example_id<br>

#### Request (Query Parameters)
Field | Type | Required | Encrypted | Description
-- | -- | -- | -- | --
id | string | Yes | No | The unique identifier for the record

#### Response 
HTTP Status Code | Response Body
-- | --
200  | <code>{<br> "message": { "success":  "Record <record_id> deleted successfully" } }
400  | <code>{ "message": { "error": "Missing Parameter. Record id is missing in URI arguments" } }
404  | <code>{ "message": { "error": "Resource Not Found. Record with id <record_id> doesn't exist" } }
403  | <code>{ "message": { "error": "Access Denied. Record <record_id> doesn't belong to the current user <user_id>" } }

## Get all records for the current user
<code>GET /records<br>

#### Request 
*No JSON or query parameters*

#### Successful response 
<code>[
    {
        &emsp;"id": "example_id",
        &emsp;"name": "example_name",
        &emsp;"login": "example_login",
        &emsp;"password": "example_password",
        &emsp;"is_favorite": true,
        &emsp;"is_deleted": false,
        &emsp;"creation_time": "2022-02-23T10:20:30Z",
        &emsp;"update_time": "2022-02-23T10:20:30Z",
        &emsp;"user_id": "example_user_id", 
        &emsp;"additional_fields": []
    },
    {
        &emsp;"id": "example_id_2",
        &emsp;"name": "example_name_2",
        &emsp;"login": "example_login_2",
        &emsp;"password": "example_password_2",
        &emsp;"is_favorite": false,
        &emsp;"is_deleted": true,
        &emsp;"creation_time": "2022-02-23T10:20:30Z",
        &emsp;"update_time": "2022-02-23T10:20:30Z",
        &emsp;"user_id": "example_user_id",
        &emsp;"additional_fields": [
              &emsp;&emsp;{
                 &emsp; &emsp; &emsp;"id": "example_id",
                 &emsp; &emsp; &emsp;"name": "example_name",
                 &emsp; &emsp; &emsp;"value": "example_value",
                 &emsp; &emsp; &emsp;"record_id": "example_id_2"
              &emsp;&emsp;}
         &emsp;]
    }
]</code>

#### Error response 
HTTP Status Code | Response Body
-- | --
404  | <code>{ "message": { "error": "Resource Not Found. Current user <user_id> has no records" } }









