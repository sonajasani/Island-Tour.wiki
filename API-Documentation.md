## API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Resorts API:
* A logged in user can view all Resorts.
   * GET /api/resorts
* A logged in user should be able to post (create) a new Resort.
   * POST /api/resorts
* A user who owns a Resort can update their posts.
   * PUT /api/resorts/:resortId
* A user who owns a Resort can delete their posts.
   * DELETE /api/resorts/:resortId


## Reviews API:
* A logged in user should be able to view all reviews for a Resort.
   * GET /api/reviews
* A logged in user should be able to create a review on Resorts. 
   * POST /api/reviews
* A logged in user who created a review should be able to edit a review.
   * DELETE /api/reviews/:reviewId
* A logged in user who owns/created a review should be able to delete a review.
   * PUT /api/reviews/:reviewId


## Bookings API:
* A logged in user should have access to all bookings.
   * GET /api/bookings
* A logged in user should be able to create a booking.
   * POST /api/bookings
* Logged in user can delete their booking.
   * DELETE /api/bookings/:bookingId
* Logged in user can edit their booking.
   * PUT /api/bookings/:bookingId

## User Profile API:
* Logged in user can delete their account with the site.
   * DELETE /api/users/:userId
* Logged in user can edit their profile info.
   * PUT /api/users/:userId
