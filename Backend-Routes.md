# HTML

`GET`  `StaticPagesController#root`

# API ENDPOINTS

`users`

`POST /api/users` - sign up

---
`session`

`POST /api/session` - log in

`DELETE /api/session` - log out

--- 

`bookings`

`GET /api/bookings` - return a relevant booking

`GET /api/bookings/:id` - show bookings

`POST /api/spots/:spot_id/bookings` - creates booking

`PATCH /api/bookings/:id` - edit booking

`DELETE /api/bookings/:id` - remove booking

---
`spots`

`GET /api/spots` - index spots

`GET /api/spots/:id` - show spots

`POST /api/spots` - create spot

`PATCH /api/spots/:id` - edit spots

`DELETE /api/spot/:id` - remove a spot

---
`reviews`

`POST /api/spots/:spot_id/reviews` - create review

`PATCH /api/spots/:spot_id/reviews/:id` - edit review

`DELETE /api/reviews/:id` - delete review
