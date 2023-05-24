# HTML
---
* GET/ StaticPageController#FrontendIndex
---
# API Endpoints
---
## users
* `GET /api/user` -retrieves user information, current reservations, places they've dined
* `POST /api/user` -Sign up

## session
* `GET /api/session` -restores session
* `POST /api/session` -log in
* `DELETE /api/session` -log out

## restaurants
* `GET /api/restaurants` -retrieves all restaurants
* `GET /api/restaurants/:id` -retrieves restaurant by id
* `GET /api/restaurants?cuisine=:cuisine` -retrieves all restaurants by cuisine
* `GET /api/restaurants?city=:city` -retrieves all restaurants by city

## reservations
* `GET /api/reservations` -retrieves all reservations
* `GET /api/reservations/:id` -retrieves reservation by id
* `POST /api/reservations` -creates a new reservation
* `PUT /api/reservations/:id` -updates an existing reservation
* `DELETE /api/reservations/:id` -deletes a reservation by id

## reviews
* `GET /api/reviews` -retrieves all reviews
* `GET /api/reviews/:id` -retrieves review by ID
* `POST /api/reviews` -creates a new review
* `PUT /api/reviews/:id` -updates an existing review
* D`ELETE /api/reviews/:id` -deletes a review by ID