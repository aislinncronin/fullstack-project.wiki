# Frontend Routes 
***

* `/homes` -homepage, home feed 
* `/homes/:homeId` -home show page
* `/users/:usersId` -user profile page 
* `/search/home?querystring` - home search
* `/homes/:homeId/booking/new` - create a booking
* `/booking/:bookingId` -booking show page 
* `/booking/:bookingId/edit` -booking edit page 

# API Endpoints
***

homes
* `GET /api/homes` -fetch all homes(can be filtered)
* `GET /api/homes/:id` -fetch one home

users
* `GET /api/users/:id` - fetch user for show page
* `POST /api/users` -signup 

bookings
* `GET /api/bookings` -fetches relevant bookings
* `GET /api/bookings/:id` - fetches one booking
* `POST /api/bookings/new` -creates a new booking
* `PATCH /api/bookings/:id` -edit a booking
* `DELETE /api/bookings/:id` -delete a booking



