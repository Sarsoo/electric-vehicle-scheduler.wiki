# /api/auth/login

### POST

For retrieving an access token for a provided user, generating a new one if a user does not have one saved.
Provide a request JSON body of the following,

`{"username": <username>, "password": <password>}`

To check the password, 200 status code on response for a correct password, 401 for a mismatch.
For a correct response, an access token is included to use for authenticating further requests

`{`
`'message': 'password match',`
`'token': <access_token>,`
`'status': 'ok'`
`}`

# /api/auth/logout

### GET

Clears a user's access token