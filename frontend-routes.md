# Frontend Routes

Components are organized as follows:

* `Root`
	* `App`
		* `NavBar`
		* `Main` (routes defined below)
		* `Footer`

The following routes, defined in `App`, will render components in the `Main` component.

* `/`
	* `Splash`
* `/login`
	* `SessionForm`
* `/signup`
	* `SessionForm`
* `/feed`
	* `ProfileColumn`
	* `WorkoutIndex`
		* `WorkoutIndexItem`
* `/users/:userId`
	* `ProfileComponent`
	* `StatsComponent`
* `/routes/new`
	* `RouteForm`
* `/routes/:routeId`
	* `RouteShow`
* `/routes/:routeId/edit`
	* `RouteForm`
* `/users/:userId/routes`
	* `RouteIndex`
		* `RouteIndexItem`
* `/workouts/new`
	* `WorkoutForm`
* `/workouts/:workoutId`
	* `WorkoutShow`
* `/workouts/:workoutId/edit`
	* `WorkoutForm`
* `/users/:userId/workouts`
	* `WorkoutIndex`
		* `WorkoutIndexItem`