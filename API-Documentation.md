## API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Resorts API:
* A logged in user can view all Resorts.
   * GET /api/resorts
* A logged in user should be able to post (create) a new Resort.
   * POST /api/resorts
* A user who owns a Resort can update their posts.
   * PUT /api/resorts
* A user who owns a Resort can delete their posts.
   * DELETE /api/resorts


## Bookings API:
* A logged in user should have access to all bookings.
   * GET /api/bookings
* A logged in user should be able to create a booking.
   * POST /api/bookings
* Logged in user can delete their booking.
   * DELETE /api/bookings/:bookingId
* Logged in user can edit their booking.
   * PUT /api/bookings/:bookingId