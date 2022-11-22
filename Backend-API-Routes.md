## `Users`

* `GET /api/users` - Displays current user information, matched users
* `POST /api/users` - Create New User
* `GET /api/users/:userId` Returns specific user's info

## `Session`

* `POST /api/session` - login user
* `DELETE /api/session` - logout user

## `Campgrounds`

* `GET /api/campgrounds/` - All campgrounds
* `GET /api/campgrounds/:id` - Single Campground
  * w / associated reviews
  * w / associated amenities
* `POST /api/host` - Create a new campground
* `PUT  /api/host/campgrounds/:id` - Update a Campground 
* `DELTE  /api/host/campgrounds/:id` - Delete a Campground 

## `Bookings`

* `GET /api/bookings` - bookings index
* `POST /api/bookings` - book a campground
* `PUT /api/bookings/:id` - Edit a booking
* `DELETE /api/bookings/:id` - Cancel a booking

## `Reviews`

* `GET /api/reviews` - find all reviews by user
* `POST /api/reviews` - post a review
* `PUT /api/reviews/:id` - Edit review
* `DELETE /api/reviews/:id` - Delete review


