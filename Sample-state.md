```javascript
{
 entities: {
   users: {
      1: {
        id: 1,
        username: "kaiwen",
        email: "kliu33@buffalo.edu"
      },
      2: {
        id: 2,
        username: "random",
        email: "random@random.com"
      }
   },
   channels: {
      1: {
        id: 1,
        name: "App Academy",
        creator_id: 1
      },
      2: {
        id: 2,
        name: "Random People",
        creator_id: 2
      }
   },
   messages: {
      1: {
        id: 1,
        body: "I LOVE APP ACADEMY",
        author_id: 1,
        channel_id: 1
      },
      2: {
        id: 2,
        body: "RANDOM",
        author_id: 2,
        channel_id: 2
      }
   },
   reactions: {
      1: {
         id: 1,
         message_id: 1,
         author_id: 1
      },
      2: {
         id: 2,
         message_id: 1,
         author_id: 2
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}

```