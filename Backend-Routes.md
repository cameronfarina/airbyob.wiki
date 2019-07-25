```javascript
**users**
* GET / api / users - returns the user information
* POST / api / users - sign up

## session
* POST / api / session - log in
* DELETE / api / session - log out

## listings
* GET / api / listings - returns relevant listings(filtered by data / params)
* GET / api / listings /: id - returns listing
* POST / api / listings - creates a listing
* PATCH / api / listings /: id - edit a listing
* DELETE / api / listings /: id - remove a listing

## reviews
* POST / api / listings /: listing_id / review - create review
* DELETE / api / listings /: listing_id / review - delete review
```