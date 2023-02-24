## General info about the endpoint 
The *Additional Fields* endpoint enables users to manage their Additional fields. Additional fields are linked to records, they can't exist independently. Users can perform the following operations:


HTTP Method  | Description
-- |  --
POST  | Create a new additional field
PUT  | Edit an existing additional field
DELETE  | Delete an additional field
GET  | Get all additional fields for the current user

### Authentication
This endpoint requires authentication, token recieved after login procedure included in `x-access-token` header.

### Request/Response
The API accepts and returns JSON. The request and response for each operation is described below.

## Create a new additional field
<code>POST /additional_fields<br>

#### Request (JSON Body)
Parameter | Type | Required | Nullable | Description
-- | -- | -- | -- | --
id | string | Yes | No | The ID of the new additional field
name | string | Yes | No | The name associated with the new additional field
value | string | Yes | No | The value (content) for the new additional field
record_id | string | Yes | No | The record id associated with the new additional field

#### Response 
HTTP Status Code | Response Body
-- | --
201  | <code>{<br> "message": { "success":  "Additional field <additional_field_id> created" } }
404  | <code>{ "message": { "error": "Resource Not Found. Record with id <record_id> doesn't exist" } }
403  | <code>{ "message": { "error": "Access Denied. Record <record_id> doesn't belong to the current user <user_id>" } }
409  | <code>{ "message": { "error": "Resource Already Exists. Additional field with id <additional_field_id> already exists" } }
400  | <code>{ "message": { "name": "This JSON body argument is missing at all or it's value is null" } }
400  | <code>{"message": { "value": "This JSON body argument is in wrong format. Correct format is IV:Data", "name": "This JSON body argument is an empty string"} }


## Edit an existing additional field
<code>PUT /additional_fields<br>

#### Request (JSON Body)
Parameter | Type | Required | Nullable | Description
-- | -- | -- | -- | --
id | string | Yes | No | The ID of the existing additional field
name | string | Yes | No | The name associated with the existing additional field
value | string | Yes | No | The value (content) for the existing additional field
record_id | string | Yes | No | The record id associated with the existing additional field

#### Response 
HTTP Status Code | Response Body
-- | --
200  | <code>{<br> "message": { "success":  "Additional field <additional_field_id> changed successfully" } }
404  | <code>{ "message": { "error": "Resource Not Found. Additional field with id <additional_field_id> doesn't exist" } }
403  | <code>{ "message": { "error": "Access Denied.  Additional field <additional_field_id> doesn't belong to the current user <user_id>" } }
400  | <code>{ "message": { "name": "This JSON body argument is missing at all or it's value is null" } }
400  | <code>{"message": { "login": "This JSON body argument is in wrong format. Correct format is IV:Data", "name": "This JSON body argument is an empty string"} }


## Delete a additional field
<code>DELETE /additional_fields?id=example_id<br>

#### Request (Query Parameters)
Field | Type | Required | Description
-- | -- | -- | --
id | string | Yes | The unique identifier for the additional field

#### Response 
HTTP Status Code | Response Body
-- | --
200  | <code>{<br> "message": { "success":  "Record <record_id> deleted successfully" } }
400  | <code>{ "message": { "error": "Missing Parameter. Record id is missing in URI arguments" } }
404  | <code>{ "message": { "error": "Resource Not Found. Record with id <record_id> doesn't exist" } }
403  | <code>{ "message": { "error": "Access Denied. Record <record_id> doesn't belong to the current user <user_id>" } }

## Get all the record's additional fields
<code>GET /additional_fields<br>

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
        &emsp;"user_id": "example_user_id"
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
        &emsp;"user_id": "example_user_id"
    }
]</code>

#### Error response 
HTTP Status Code | Response Body
-- | --
404  | <code>{ "message": { "error": "Resource Not Found. Current user <user_id> has no additional fields" } }