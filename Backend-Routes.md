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

`GET /api/bookings` - index bookings

`GET /api/bookings/:id` - show bookings

`POST /api/bookings` - creates booking

`PATCH /api/bookings/:id` - update booking

`DELETE /api/bookings/:id` - remove booking

---
`spots`

`GET /api/spots` - index spots

`GET /api/spots/:id` - show spots

---
`reviews`

`POST /api/spots/:spot_id/reviews` - create review

`PATCH /api/spots/:spot_id/reviews/:id` - edit review

`DELETE /api/reviews/:id` - delete review
