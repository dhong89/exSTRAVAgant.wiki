```{
  entities: {
    users: {
      1: {
        id: 1,
        userName: "ladder_six",
        firstName: "ladder",
        latName: "six",
        gender: "male",
        location: "ny",
        birthday: 04/11/1990,
        email: "ladder_six@gmail.com"
      },
      2: {
        id: 2,
        userName: "the_roka",
        firstName: "the",
        latName: "roka",
        gender: "female",
        location: "ny",
        birthday: 04/12/1990
        email: "the_roka@gmail.com"
      },
    },
    routes: {
      0: {
        id: 0,
        routeName: "Quick 3 miles",
        estimatedMoveTime: 10:12,
        transportation: "running",
        distance: 3.01,
        elevation: 120,
        athleteId: 2,
        image_url: "www.google.com"

      },
      1: {
        id: 1,
        name: "10k Prep",
        estimatedMoveTime: 10:12,
        transportation: "running",
        distance: 6.2,
        elevation: 410,
        authorId: 1
        image_url: "www.google.com"
      }
    },
    workouts: {
      1: {
        id: 1
        title: "my workout",
        date: 03-30-2020,
        time: 00:20,
        sport: "running",
        description:  "short walk",
        userId: 1,
      },
      2: {
        id: 2
        title: Marathon Prep,
        date: 02-22-2020,
        time: 00:56,
        sport: "running",
        description:  "short run",
        user_id: 2,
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