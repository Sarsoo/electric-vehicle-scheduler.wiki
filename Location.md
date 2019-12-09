# /api/location

### GET (admin required)

Get all locations

# /api/location/\<location-id>

For this endpoint the location is inferred from the provided location-id

### GET

The get method returns information about a location,

`{
    "location": {
        "chargers": [],
        "location_id": "location1",
        "queue": []
    },
    "status": "ok"
}`

It also provides information about registered chargers if available

### POST (admin required)

Currently no available changes for a location

### PUT (admin required)

Create a new location, no request body required

### DELETE (admin required)

Delete a location

# /api/location/\<location-id>/queue

For adding and removing users from the queue at a location

### PUT

Add current user to queue

### DELETE

Remove current user from queue

# /api/location/\<location-id>/charger

### GET

Get a list of chargers at a location

# /api/location/\<location-id>/charger/\<charger-id>

### GET

Get information about a particular charger, charger-id, at a location, eg

`{
    "charger": {
        "active_session": null,
        "charger_id": "charger1",
        "location_id": "location1",
        "state": "available"
    },
    "status": "ok"
}`

active_session is null if free, this can also be seen from the state of 'available'. If the charger is being used, the active_session is the integer session id of the currently active session

### POST (admin required)

The POST methods allows the state of a charger to be altered, the intention of this being the arduino can update the backend with the state of the charger as sessions start and end.
This is done by providing the new state in the JSON body of the request,

`{"state": <new-state>}`

Which can be one of,

* charging
* full
* available

### PUT (admin required)

Create a new charger

### DELETE (admin required)

Delete a charger


# /api/location/\<location-id>/charger/\<charger-id>/session

The session endpoint is for information about the currently active session if available

### GET

Get information about the current active session. If there is a session running a session object will be sent with the status code 200,

`{
    "session": {
        "charger_id": "charger1",
        "end_time": null,
        "location_id": "location1",
        "session_id": 2,
        "start_time": "Mon, 09 Dec 2019 18:25:50 GMT",
        "user": {
            "state": "connected_charging",
            "type": "user",
            "username": "sarsoo"
        }
    },
    "status": "ok"
}`

If there is no session then a 404 code will be returned.

### POST (admin required)

Currently no changes can be made of a session

### PUT (admin required)

Create a new session, the username for the session can be specified in the JSON body of the request,

`{"username": <username>}`

### DELETE (admin required)

End the currently running session
