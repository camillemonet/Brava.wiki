# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### users

* `GET /api/users` - returns the user information of displayed workouts
* `POST /api/users` - sign up

### session

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### routes

* `GET /api/routes` - returns relevant routes
* `GET /api/routes/:id` - returns a route
* `POST /api/routes` - creates a route
* `PATCH /api/routes/:id` - edits a route
* `DELETE /api/routes/:id` - removes a route

### workouts

* `GET /api/workouts` - returns relevant workouts
* `GET /api/workouts/:id` - returns a workout
* `POST /api/workouts` - creates a workout
* `PATCH /api/workouts/:id` - edits a workout
* `DELETE /api/workouts/:id` - removes a workout