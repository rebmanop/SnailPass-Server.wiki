
The Record endpoint enables users to manage their records. Users can perform the following operations:

* POST - create new records
* GET - retrieve records
* PUT - update existing records
* DELETE - delete records

### Authentication
This endpoint requires authentication, using the bearer token authentication.

### Request/Response
The API accepts and returns JSON. The request and response for each operation is described below.

### Record Request
All requests to the Record endpoint require the following parameters:

* id - a unique identifier for the record
* name - the name of the record
* login - the login associated with the record
* password - the password associated with the record
* is_favorite - a boolean flag indicating if the record is a favorite
* is_deleted - a boolean flag indicating if the record is deleted