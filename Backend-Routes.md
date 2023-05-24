# HTML
---
* GET/ StaticPageController#FrontendIndex
---
# API Endpoints
---
## users
* `GET /api/users/:id` -Retrieves user information, current reservations, places they've dined
* `POST /api/users` -Sign up
* `GET /api/users/:id/reviews` -Retrieves reviews given by a specific user

## session
* `GET /api/session` -restores session
* `POST /api/session` -log in
* `DELETE /api/session` -log out

## restaurants
* `GET /api/restaurants` -retrieves all restaurants
* `GET /api/restaurants/:id` -retrieves restaurant by id
* `GET /api/restaurants/:id/:reviews` -retrieves all reviews for a specific restaurant
* `GET /api/restaurants?cuisine=:cuisine` -retrieves all restaurants of specific cuisine
* `GET /api/restaurants?city=:city` -retrieves all restaurants by specific city

## reservations
* `GET /api/reservations/:id` -retrieves reservation by id
* `POST /api/reservations` -creates a new reservation
* `PUT /api/reservations/:id` -updates an existing reservation
* `DELETE /api/reservations/:id` -deletes a reservation by id

## reviews
* `GET /api/reviews/:id` -retrieves review by ID
* `POST /api/reviews` -creates a new review
* `PUT /api/reviews/:id` -updates an existing review
* `DELETE /api/reviews/:id` -deletes a review by ID