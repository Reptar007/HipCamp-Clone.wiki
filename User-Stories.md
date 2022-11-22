## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Campgrounds

### Create a Campground

* When I am logged in, I want to be able to create a campground for other users to book
  * When I am on `/host`:
    * Create a campground with different features and images

### All Campgrounds

* When I am logged in and on the page `/`
  * I want to be able to see all campgrounds available to me on the website

* When I am logged in and on the page `/host/campgrounds`
  * I want to see all my current campgrounds that I host


### Updating Campground

* When I am logged in and on the page `campgrounds/:campgroundId` or `/host`
  * I want to update the information on a specific campground that I host

### Deleting Campground

* When I am logged in and on the page `campgrounds/:campgroundId` or `/host`
  * I want to delete a specific campground that I host

## Bookings

### Create a Booking

* When I am logged in and on the page `campgrounds/:campgroundId`
  * I want to be able to book a campground based on a start date and an end date
  * I should not be able to book when some other user already has those dates booked

### View Bookings

* When I am logged in and on the page `/bookings`
  * I should see all my current bookings

### Update Bookings

* When I am logged in and on the page `/bookings/:bookingId`
  * I should be able to update any current bookings

### Delete Bookings

* When I am logged in and on the page `/bookings/:bookingId`
  * I should be able to delete any current bookings


