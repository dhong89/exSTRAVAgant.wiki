# BACKEND ROUTES

## HTML:
* GET/ StaticPagesController#root.

## API Endpoints:
### users
* GET /api/users - gets user information needed to display proper feed and workouts.
* POST /api/users - signs up a user.

### session
* POST /api/session - log in.
* DELETE /api/session - log out.

### routes
* GET /api/routes - gets all routes relating to the current user.
* GET /api/routes/:id - gets information related to the specific route.
* POST /api/routes - creates a new route.
* PATCH /api/routes/:id - edits an existing route.
* DELETE /api/routes/:id - deletes an existing route.

### workouts
* GET /api/workouts - gets all workouts relating to the current user.
* GET /api/workouts/:id - gets information related to the specific workout.
* POST /api/workouts - creates a new workout.
* PATCH /api/workouts/:id - edits an existing workout.
* DELETE /api/workouts/:id - deletes an existing workout.