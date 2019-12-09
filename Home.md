Documentation
==============

There are four main object types making up the system, of which three have a parent-child relationship.

* User
* Location (The entire location, eg an office building, car park)
  * Charger (A single charging station or parking spot)
    * Session (A charging session representing a user using the charger)

The API is accessed via the url [https://ev-scheduler.appspot.com](https://ev-scheduler.appspot.com) and uses HTTP requests to exchange data with json responses.

The API also currently uses [basic http authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) where an authorization header is added to each request to allow acces.
With each request include a header of key '`Authorization`' and value '`Basic <b64encoded_creds>`' where the b64encoded_creds are laid out as follows `b64encode("<username>:<password>")`.

Authenticating in this way reduces the meaning of logging in or out, however a login endpoint still remains in order to check the password before proceeding with further requests.