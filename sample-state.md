```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Jamie"
            },
            2: {
                id: 2,
                username: "Baha"
            }
        },
        photos: {
            18: {
                id: 18,
                title: "Nature",
                description: "A Beatiful Day in California",
                userId: 1,
            },
            27: {
                id: 27,
                title: "Rainbow",
                description: "Trying to Go Under the Rainbow",
                userId: 4,
            }
        },
        follows: {
            47: {
                id: 47,
                followedId: 1,
                followerId: 10
            },
            52: {
                id: 52,
                followedId: 2,
                followerId: 7
            }
        }
    },
    session: {
        id: 22,
    },
    ui: {
        loading: true/false
        modal: true/false

    },
    errors: {
        login: ["Username can not be blank"],
  }
}
```
