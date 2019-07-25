```javascript
Root
  App
    Navbar
    { main component }
    Footer

Main Components:
  /index (while logged out)
    Splash
    BookingForm

  /index (while logged in)
    WhatCanWeHelpYouFindComponent
    RecommendedForYouComponent
    TravelTheWorldComponent

  /login
    SessionForm

  /signup
    SessionForm

  /users/show/userId
    UserProfileComponent
  
  /homes
    FilterComponent
    TravelTheWorldComponent
    LuxeComponent
    TopPlacesToStayComponent

  /location/homes
    FilterComponent
    ListingListComponent
    GoogleMapComponent

  /rooms/listingId
    IndividualListingComponent
      BookingComponent
      DisplayPhotosComponent
      GoogleMapComponent
      CalendarComponent
      ReviewComponent
```