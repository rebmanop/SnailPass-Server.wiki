Resource Description
The Record endpoint enables users to manage their records. Users can perform the following operations:

POST - create new records
GET - retrieve records
PUT - update existing records
DELETE - delete records
Authentication
This endpoint requires authentication, using the bearer token authentication.

Request/Response
The API accepts and returns JSON. The request and response for each operation is described below.

Record Request
All requests to the Record endpoint require the following parameters:

id - a unique identifier for the record
name - the name of the record
login - the login associated with the record
password - the password associated with the record
is_favorite - a boolean flag indicating if the record is a favorite
is_deleted - a boolean flag indicating if the record is deleted
Create Record
POST /api/record
Create a new record.

Request Body:

json
Copy code
{
    "id": "example_id",
    "name": "example_name",
    "login": "example_login",
    "password": "example_password",
    "is_favorite": true,
    "is_deleted": false
}
Response Body:

json
Copy code
{
    "message": "Record example_id created"
}
Get Records
GET /api/record
Retrieve all records associated with the current user.

Response Body:

json
Copy code
[
    {
        "id": "example_id",
        "name": "example_name",
        "login": "example_login",
        "password": "example_password",
        "is_favorite": true,
        "is_deleted": false,
        "creation_time": "2022-02-23T10:20:30Z",
        "update_time": "2022-02-23T10:20:30Z",
        "user_id": "example_user_id"
    },
    {
        "id": "example_id_2",
        "name": "example_name_2",
        "login": "example_login_2",
        "password": "example_password_2",
        "is_favorite": false,
        "is_deleted": true,
        "creation_time": "2022-02-23T10:20:30Z",
        "update_time": "2022-02-23T10:20:30Z",
        "user_id": "example_user_id"
    }
]
Update Record
PUT /api/record
Update an existing record.

Request Body:

json
Copy code
{
    "id": "example_id",
    "name": "new_example_name",
    "login": "new_example_login",
    "password": "new_example_password",
    "is_favorite": false,
    "is_deleted": true
}
Response Body:

json
Copy code
{
    "message": "Record example_id changed successfully"
}
Delete Record
DELETE /api/record?id=example_id
Delete an existing record.

Response Body:

json
Copy code
{
    "message": "Record example_id deleted successfully"
}