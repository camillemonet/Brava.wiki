```javascript
{
  entities: {
    workouts: {
      1: {
        id: 1,
        type: "run",
        userId: 11,
        duration: 37,
	routeId: 1,
        elevation: null,
        title: "My favorite run",
        description: "Short jog around campus",
        runType: "outdoor",
        dateCompleted: "08/14/20"
      },
      2: {
        id: 2,
        type: "cycle",
        userId: 25,
        duration: 28,
	routeId: 2,
        elevation: 663,
        title: "Biking downtown",
        description: "Biking into the city from my house",
        runType: null,
        dateCompleted: "07/24/20"
      }
    },
    routes: {
      1: {
        id: 1,
        locationPoints: [[-122.4543493,37.7729195], [-122.4460452,37.7739372], [-122.4478476,37.7824002], [-122.4559372,37.7814505], [-122.4543708,37.77314]],
        totalDistance: 2.08,
        userId: 11,
      },
      2: {
        id: 2,
        locationPoints: [[-122.4256952,37.6668364], [-122.4227769,37.6781817], [-122.4524744,37.695638], [-122.4610574,37.6897292], [-122.4533327,37.6803555]],
        totalDistance: 4.22,
        userId: 25,
      }
    },
    users: {
      11: {
        id: 11,
        username: "brava_brian",
        email: "brava_brian@gmail.com", 
	createdRoutes: [1],
	completedWorkouts: [1, 2]
      },
      25: {
        id: 25,
        username: "brava_brianna",
        email: "brava_brianna@gmail.com", 
	createdRoutes: [2],
	completedWorkouts: [2],
        imgUrl: "https://cdn.pixabay.com/photo/2016/11/29/05/46/adult-1867618_960_720.jpg"
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    workoutForm: ["Workout type cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```