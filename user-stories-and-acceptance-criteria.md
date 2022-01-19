***
## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up through a page form.
* When I'm on the ```/signup``` page:
  * I would like to be able to enter an email, username, and password on a clearly organized form.
  * I would like the website to log me in after completing the sign-up form in order to immediately access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to display a list of the validations I failed to meet, and then repopulate the form with the valid entries 
(excluding password) so that I may retry without needing to refill forms I entered valid data into.

### Log in
* As a registered and authorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the ```/login``` page:
  * I would like to be able to enter my email and password on a clearly organized form.
  * I would like the website to log me in after completing the sign-in form in order to immediately access the site's functionality.
  * When I enter invalid data on the log-up form:
    * I would like the website to notify me of this with an error message.

### **Demo User**
 * As an unregistered and unauthorized user, I would like an easily accessible and clear button on both the ```/signup``` and ```/``` pages to 
   allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the ```/signup``` or ```/login``` pages:
    * I can click on a Demo User button to log me in and allow me access as a logged in user.
      * I'll be able to test the site's features and functionality without needing to stop and enter credentials.

### Log Out 
* As a logged in user, I want to easily log out with a LogOut button on the navigation bar
* While on any page of the site:
  * I can log out of my account and be redirected to the login page.
    * So that I can easily log out to keep my information secure.


***

### Surfboard Listing

#### View Surfboard Listing
* As a user, regardless of being logged in, I want to be able to view a selection of available surfboards.
  * So that I can see what is available, I would also like to visit the individual Surfboard listing page.

#### Create Surfboard Listing
* As a logged in user, I want to be able to create new surfboard listings. I can do so by clicking the “add listing” for creation of a new listing on the profile button:
  * I can choose a description, location, and image (if I want one) for my new surfboard listing then press “create”.
    * I am redirected to my surfboard listing page at ```/surfboards/:surfboardId``` page.

#### Update a Surfboard Listing
* As a logged in owner of a listing, I can edit the listing in any way like how I created it.
  * When I'm on ```/surfboards/:surfboardId``` page...
    * I can chose to edit the surfboard listing.

### Delete a Surfboard Listing
* As a logged in owner of a listing, I can delete the listing.
  * When I'm on ```/surfboards/:surfboardId``` page...
    * I can chose to delete the surfboard listing.

***

### Rental Request

#### View Personal Rental Requests
* As a logged in user I want to be able to view surfboards I sent rental requests for.
  * Clicking them takes me to the individual listing page.

#### Create Rental Request
* As a logged in user, I want to be able to create a rental request. I can do so by clicking the “request rental” for creation of a new rental request:
  * I can choose a date for my new surfboard rental request then press “request”.
    * I am redirected to the surfboard listing page at ```/surfboards/:surfboardId``` page and it shows appropriately that my request has been made.

#### Update a Rental Request
* As a logged in user who posted a request for a surfboard, I can edit the request and change the date.
  * When I'm on ```/surfboards/:surfboardId``` page...
    * I can chose to edit the surfboard rental request.

### Delete a Rental Request
* As a logged in user who posted a request for a surfboard, I can delete the request.
  * When I'm on ```/surfboards/:surfboardId``` page...
    * I can chose to delete the rental request.

***