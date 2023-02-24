## General info about the endpoint 
The *Notes* endpoint enables users to manage their notes. Users can perform the following operations:


HTTP Method  | Description
-- |  --
POST  | Create a new note
PUT  | Edit an existing note
DELETE  | Delete a note
GET  | Get all notes for the current user

### Authentication
This endpoint requires authentication, token recieved after login procedure included in `x-access-token` header.

### Request/Response
The API accepts and returns JSON. The request and response for each operation is described below.

## Create a new note
<code>POST /notes<br>

#### Request (JSON Body)
Parameter | Type | Required | Nullable | Encrypted | Description
-- | -- | -- | -- | -- | --
id | string | Yes | No | No | The ID of the new note
name | string | Yes | No | Yes | The name associated with the new note
content | string | Yes | No | Yes | The content of the new note
is_favorite | boolean | Yes | No | No | Whether or not the new note is a favorite
is_deleted | boolean | Yes | No | No | Whether or not the new note has been deleted

#### Response 
HTTP Status Code | Response Body
-- | --
201  | <code>{<br> "message": { "success":  "Note <note_id> created" } }
409  | <code>{ "message": { "error": "Resource Already Exists. Note with id <note_id> already exists" } }
400  | <code>{ "message": { "name": "This JSON body argument is missing at all or it's value is null" } }
400  | <code>{"message": { "content": "This JSON body argument is in wrong format. Correct format is IV:Data", "name": "This JSON body argument is an empty string"} }


## Edit an existing note
<code>PUT /notes<br>

#### Request (JSON Body)
Parameter | Type | Required | Nullable | Encrypted | Description
-- | -- | -- | -- | -- | --
id | string | Yes | No | No | The ID of the existing note
name | string | Yes | No | Yes | The name associated with the existing note
content | string | Yes | No | Yes | The content of the existing  note
is_favorite | boolean | Yes | No | No | Whether or not the existing note is a favorite
is_deleted | boolean | Yes | No | No | Whether or not the existing note has been deleted

#### Response 
HTTP Status Code | Response Body
-- | --
200  | <code>{<br> "message": { "success":  "Note <note_id> changed successfully" } }
404  | <code>{ "message": { "error": "Resource Not Found. Note with id <note_id> doesn't exist" } }
403  | <code>{ "message": { "error": "Access Denied. Note <note_id> doesn't belong to the current user <user_id>" } }
400  | <code>{ "message": { "name": "This JSON body argument is missing at all or it's value is null" } }
400  | <code>{"message": { "content": "This JSON body argument is in wrong format. Correct format is IV:Data", "name": "This JSON body argument is an empty string"} }


## Delete a note
<code>DELETE /notes?id=example_id<br>

#### Request (Query Parameters)
Field | Type | Required | Encrypted | Description
-- | -- | -- | -- | --
id | string | Yes | No | The unique identifier for the note

#### Response 
HTTP Status Code | Response Body
-- | --
200  | <code>{<br> "message": { "success":  "Note <note_id> deleted successfully" } }
400  | <code>{ "message": { "error": "Missing Parameter. Note id is missing in URI arguments" } }
404  | <code>{ "message": { "error": "Resource Not Found. Note with id <note_id> doesn't exist" } }
403  | <code>{ "message": { "error": "Access Denied. Note <note_id> doesn't belong to the current user <user_id>" } }

## Get all notes for the current user
<code>GET /notes<br>

#### Request 
*No JSON or query parameters*

#### Successful response 
<code>[
    {
        &emsp;"id": "example_id",
        &emsp;"name": "example_name",
        &emsp;"content": "example_content",
        &emsp;"is_favorite": true,
        &emsp;"is_deleted": false,
        &emsp;"creation_time": "2022-02-23T10:20:30Z",
        &emsp;"update_time": "2022-02-23T10:20:30Z",
        &emsp;"user_id": "example_user_id"
    },
    {
        &emsp;"id": "example_id_2",
        &emsp;"name": "example_name_2",
        &emsp;"content": "example_content_2",
        &emsp;"is_favorite": true,
        &emsp;"is_deleted": false,
        &emsp;"creation_time": "2022-02-23T10:20:30Z",
        &emsp;"update_time": "2022-02-23T10:20:30Z",
        &emsp;"user_id": "example_user_id_2"
    }
]</code>

#### Error response 
HTTP Status Code | Response Body
-- | --
404  | <code>{ "message": { "error": "Resource Not Found. Current user <user_id> has no notes" } }