```javascript...```
{
  entities: {
    workouts: {
      1: {
        id: 1,
        type: "run",
        userId: 11,
        duration: 37,
	routeId: 1
      },
      2: {
        id: 2,
        type: "cycle",
        userId: 25,
        duration: 28,
	routeId: 2
      }
    },
    Routes: {
      1: {
        id: 1,
        locationPoints: [[-122.4543493,37.7729195], [-122.4460452,37.7739372], [-122.4478476,37.7824002], [-122.4559372,37.7814505], [-122.4543708,37.77314]],
        totalDistance: 2.08,
        userId: 11,
      },
      2: {
        id: 2,
        locationPoints: [[-122.4543493,37.7729195], [-122.4460452,37.7739372], [-122.4478476,37.7824002], [-122.4559372,37.7814505], [-122.4543708,37.77314]],
        totalDistance: 4.12,
        userId: 25,
      }
    },
    users: {
      11: {
        id: 11,
        username: "brava_brian",
        email: "brava_brian@gmail.com", 
      },
      25: {
        id: 25,
        username: "brava_brianna",
        email: "brava_brianna@gmail.com", 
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