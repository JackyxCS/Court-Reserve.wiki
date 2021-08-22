# Routes
## Bookings
- Users can book a court, view their bookings, update a booking, delete a booking
  - GET /api/bookings returns a JSON object of all bookings of a user
  - POST /api/bookings returns a JSON object of the newly created booking
  - PUT /api/bookings/:bookingId returns a JSON object of the updated booking
  - DELETE /api/bookings/:bookingId returns a JSON object of the deleted booking

## Listings
- Users can create a listing, view their listings, update a listing, delete a listing
  - GET /api/spots returns a JSON object of all listings
  - GET /api/spots/:spotId returns a JSON object of a specific listing
  - POST /api/spots returns a JSON object of the newly created listing
  - POST /api/spots/search returns a JSON object of listings based on a searched city
  - PUT /api/spots/:spotId returns a JSON object of the updated listing
  - DELETE /api/spots/:spotId returns a JSON object of the deleted listing

## Reviews
- Users can see their reviews, post reviews, and delete their reviews
  - GET /api/reviews returns a JSON object of all reviews of a user
  - POST /api/reviews returns a JSON object of the newly created review
  - DELETE /api/reviews/:reviewId returns a JSON object of the deleted review