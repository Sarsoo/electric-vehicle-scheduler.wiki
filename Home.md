Documentation
==============

There are four main object types making up the system, of which three have a parent-child relationship.

* User
* Location (The entire location, eg an office building, car park)
  * Charger (A single charging station or parking spot)
    * Session (A charging session representing a user using the charger)

The API is accessed via the url [https://ev-scheduler.appspot.com](https://ev-scheduler.appspot.com) and uses HTTP requests to exchange data with json responses.

The API also currently uses token autorization where an authorization header is added to each request to allow access.
With each request include a header of key '`Authorization`' and value '`Bearer <token>`' where the token is retrieved via an authentication endpoint.