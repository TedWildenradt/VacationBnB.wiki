## HTML
* GET / - StaticPagesController#Root

***

## API Endpoints
### Users
* POST /api/users - Signup new users

***
### Session
* POST /api/session - login
* DELETE /api/session - logout

***
### Homes
* GET /api/homes - return relevant homes
* GET /api/homes/:id - return home

***
### Reviews
* GET /api/reviews - get reviews
* POST /api/homes/:id/reviews - post review by home

***
### Bookings
* GET /api/bookings - return bookings
* POST /api/homes/:id/bookings - book a home
* PATCH /api/bookings/:id - edit a booking
* DELETE /api/bookings/:id - delete a booking