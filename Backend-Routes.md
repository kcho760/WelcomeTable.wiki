# HTML
---
* GET/ StaticPageController#FrontendIndex
---
# API Endpoints
---
## users
* `GET /api/users/:id` -Retrieves user information, current reservations, places they've dined
* `POST /api/users` -Sign up

## session
* `GET /api/session` -restores session
* `POST /api/session` -log in
* `DELETE /api/session` -log out

## restaurants
* `GET /api/restaurants` -retrieves all restaurants
* `GET /api/restaurants/:id` -retrieves restaurant by id
* `GET /api/restaurants?cuisine=:cuisine` -retrieves all restaurants of specific cuisine
* `GET /api/restaurants?city=:city` -retrieves all restaurants by specific city

## reservations
* `GET /api/reservations/:id` -retrieves reservation by id
* `POST /api/reservations` -creates a new reservation
* `PUT /api/reservations/:id` -updates an existing reservation
* `DELETE /api/reservations/:id` -deletes a reservation by id