## User Authentication
* Users can create an account with a first name, last name, username, email address, and password.
* Users can log in to an existing account with valid credentials.
* Users can log out of their account.

## Spots
* A spot can be created by a session user.
* Spots can be read.
* All spots owned by the session user can be read.
* A spot's details can be read.
* A spot can be updated if the session user is the owner of the spot.
* A spot can be deleted if the session user is the owner of the spot.

## Bookings
* A booking can be created by a session user if the user is not the owner of the spot.
* Bookings of the current user can be read if the user is logged in.
* All bookings of a specific spot can be read.
* A booking can be deleted if the session user created the booking OR is the owner of the spot.

