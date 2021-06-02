# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User
* `GET /users/:id` - Return user data for a single user.
* `POST /users` - Create a new user.
* `POST /users/login` - Log in the user.
* `POST /users/logout` - Logs out the user.
* `PATCH /users/` - Update a user.
* `DELETE /users/:id/` - Delete a user.

## Jaunt
* `GET /jaunts` - Return all jaunts.
* `GET /jaunts/:id` - Return jaunt data for a single jaunt.
* `POST /jaunts` - Create a new jaunt.
* `PATCH /jaunts/:id/` - Update a jaunt.
* `DELETE /jaunts/:id/` - Delete a jaunt.

## List
* `GET /lists` - Return all lists.
* `GET /lists/:id` - Return list data for a single list.
* `POST /lists` - Create a new list.
* `PATCH /lists/:id/` - Update a list.
* `DELETE /lists/:id/` - Delete a list.