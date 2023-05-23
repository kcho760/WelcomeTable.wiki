# HTML
---
* GET/ StaticPageController#FrontendIndex
---
# API Endpoints
---
## users
* GET /api/user -retrieves user information, current reservations, places they've dined
* POST /api/user -Sign up

## session
* GET /api/session -restores session
* POST /api/session -log in
* DELETE /api/session -log out

## restaurants
* GET /api/restaurants -retrieves all restaurants
* GET /api/restaurants/:id -retrieves restaurant by id
* GET /api/restaurants?cuisine=:cuisine -retrieves all restaurants by cuisine
* GET /api/restaurants?city=:city -retrieves all restaurants by city

## reservations
* GET /api/