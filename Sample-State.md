## Sample State
```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "dullahan",
        email: sleepyhollow@gmail.com,
      },
      2: {
        id: 2,
        username: "iheartcorgis",
        email: corgis@gmail.com,
      },
      3: {
        id: 3,
        username: "demo_user",
        email: demo@demo.com,
      }
    },
    photos: {
      5: {
        id: 5,
        title: "headless horseman",
        ownerId: 1,
        description: "Headless horseman riding through the night",
        photoUrl: "dullahan.jpg" 
      },
      11: {
        id: 11,
        title: "german shepherd",
        ownerId: 2,
        description: "German shepherd in the park",
        photoUrl: "germanshepherd.jpg"
      }
    }
    albums: {
      6: {
        id: 6,
        title: "Night time pictures",
        ownerId: 1,
        description: "",
      },
      12: {
        id: 12,
        title: "Pictures from Japan",
        ownerId: 7,
        description: "Special places in Japan",
      }
    }
    photo-albums: {
      1: {
        id: 1,
        photoId: 5,
        ownerId: 1,
      },
      13: {
        id: 13,
        photoId: 11,
        ownerId: 2,
      }
    }
    comments: {
      16: {
        id: 16,
        photoId: 5,
        ownerId: 1,
        body: "How can he see where he's going?",
      },
      21: {
        id: 21,
        photoId: 11,
        ownerId: 2,
        body: "What a cute dog!",
      }
    }
    tags: {
      3: {
        id: 3,
        tagName: "animals",
        photoId: 5,
      },
      7: {
        id: 7,
        tagName: "parks",
        photoId: 11,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    uploadPhoto: ["Photo title cannot be blank"],
    createAlbum: ["Album title cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```