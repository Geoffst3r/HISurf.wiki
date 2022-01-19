## `/login`
### Log in page
This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

### Sign up page
This page displays a signup form.

* `GET /signup`
* `POST /signup`

## `/`
### Home
This page displays all of the available surfboard listings, and all user related rentals and listings (if logged in).

* `GET /`

## `/surfboards/`
### Surfboards
This is a component that displays all the surfboard listings- a POST request is used to create a new listing.

* `GET /surfboards/` - Get the surfboard listings
* `POST /surfboards/` - Create new listing

## `/rentals/`
### Rentals
This is a component that displays all the rentals- a POST request is used to create a new rental request.

* `GET /rentals/` - Get the rentals
* `POST /rentals/` - Create new rental