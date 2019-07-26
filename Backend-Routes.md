## USERS
* GET / api / users - returns the user information
* POST / api / users - sign up

## SESSION
* POST / api / session - log in
* DELETE / api / session - log out

## LISTINGS
* GET / api / listings - returns relevant listings(filtered by data / params)
* GET / api / listings /: id - returns listing
* POST / api / listings - creates a listing
* PATCH / api / listings /: id - edit a listing
* DELETE / api / listings /: id - remove a listing

## BOOKINGSLOTS
* GET / api / booking_slots / :booking_slot_id -- retrieve reservation
* POST / api / booking_slots                    -- create reservation
* PATCH / api / booking_slots / :booking_slot_id -- update reservation
* DELETE / api / booking_slots / :booking_slot_id -- cancel reservation

## REVIEWS
* POST / api /: listing_id / review - create review for listing
* POST / api /: host_id / review - create review for host
* POST / api /: user_id / review - create review for user
* DELETE / api /: listing_id / review - delete review for listing
* DELETE / api /: host_id / review - delete review for host
* DELETE / api /: user_id / review - delete review for user