```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ladder_six",
        email: "ladder_six@gmail.com
      },
      2: {
        id: 2,
        username: "the_roka",
        email: "the_roka@gmail.com
      },
    },
    routes: {
      0: {
        id: 0,
        route_name: "Quick 3 miles",
        pace: 10:12,
        distance: 3.01,
        elevation: null,
        authorId: 2
      },
      1: {
        id: 1,
        name: "10k Prep",
        pace: 11:12,
        distance: 6.2,
        elevation: 410,
        authorId: 1
      }
    },
    workouts: {
      1: {
        id: 1
        date: 03-30-2020,
        workout_name: Quick Jog,
        time: 00:20,
        user_id: 1,
        route_id: 0
      },
      2: {
        id: 2
        date: 02-22-2020,
        workout_name: Marathon Prep,
        time: 00:56,
        user_id: 2,
        route_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    signUp: ["Invalid username/password"],
    signIn: ["Incorrect username/password"],
    workoutFormError: ["Workout name and date cannot be left blank"],
    routeFormError: ["Route name cannot be left blank"]
  },
  session: { currentUserId: 2 }
}