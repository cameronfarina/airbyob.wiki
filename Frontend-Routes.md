```javascript
Root
  * App
    1. Navbar
    2. { main component }
    3. Footer

Main Components:
  /index (while logged out)
    1. Splash
    2. BookingForm

  /index (while logged in)
    1. WhatCanWeHelpYouFindComponent
    2. RecommendedForYouComponent
    3. TravelTheWorldComponent

  /login
    1. SessionForm

  /signup
    1. SessionForm

  /users/show/:userId
    1. UserProfileComponent
  
  /homes
    1. FilterComponent
    2. TravelTheWorldComponent
    3. LuxeComponent
    4. TopPlacesToStayComponent

  /location/homes
    1. FilterComponent
    2. ListingListComponent
    3. GoogleMapComponent

  /rooms/listingId
    1. IndividualListingComponent
      a. BookingComponent
      b. DisplayPhotosComponent
      c. GoogleMapComponent
      d. CalendarComponent
      e. ReviewComponent
```