Sample State

```js
{
  entities: {
    events: {
      1: {
        id: 1,
        authorId: 4,
        title: "SF comedy show",
        body: “Enjoy this live independent stand up comedy show at 825 Battery 
        St, SF”,
        location: "San Francisco",
        eventDate: 11/01/2022
      },
      2: {
        id: 2,
        authorId: 3,
        title: "SF concert in the grass",
        body: “live music performances in golden gate park”,
        location: "San Francisco",
        eventDate: 11/15/2022
      }
    },
    users: {
      3: {
        id: 3,
        username: “life_of_the_party”,
        email: "party@mail.com"
      },
      4: {
        id: 4,
        username: “rave_girl2000”,
        email: "rave@mail.com
      }
    },
    tickets: {
        1: {
           id: 1,
           eventId: 2,
           ownerId: 5
        }
    },
    likes: {
        1: {
           id: 1,
           eventId: 1,
           likerId: 3
        }
    },
    follows: {
        1: {
           id: 1,
           creatorId: 4,
           followerId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: [“Incorrect username/password combination”],
    eventForm: [“Event body cannot be blank”],
  },
  session: { currentUserId: 10 }
}
```