# /api/auth/login

### POST

For checking a provided user password for subsequent use during basic authentication, provide a request JSON body of the following,

`{"username": <username>, "password": <password>}`

To check the password, 200 status code on response for a correct password, 401 for a mismatch