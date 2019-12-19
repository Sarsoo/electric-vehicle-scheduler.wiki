# /api/user

The user endpoint is for information regarding users, see the below HTTP methods for the different available actions. Each request by default uses the provided authentication credentials in order to determine which user to operate on, this can be overriden if the provided credentials are for an admin account. In this case an arbitrary username can be sepcified as a query string, for example /api/user?username=sarsoo would instead manipulate the sarsoo user.

All methods except GET require a user to be admin

### GET

The get method returns information about a user,

`{
    "status": "ok",
    "user": {
        "state": "inactive",
        "type": "user",
        "username": "sarsoo"
    }
}`

Here state refers to the users charging state and can be one of,
* inactive
* in_queue
* assigned
* connected_charging
* connected_full

### PUT (admin required)

Make changes to a user. To change a users password send a put request to /api/user with the following json body

`{
"current_password": <user's current password>,
"password": <new password>
}`

To change a users notification token send a put request to /api/user include the following json

`{
"notification_token": <notification_token>
}`

### POST (admin required)

Create a new user, send the below,

`{
"username": <desired username>,
"password": <password>
}`


### DELETE (admin required)

Delete a user