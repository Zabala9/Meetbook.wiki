```js

{
    entities: {
        users: {
            11: {
                id: 11,
                name: "Steven",
                lastname: "Zabala",
                email: "zabalasteven9@gmail.com"
            },
            12: {
                id: 12,
                name: "Andres",
                lastname: "Varon",
                email: "stevenzabala@gmail.com"
            },
            13: {
                id: 13,
                name: "Yamile",
                lastname: "Varon",
                email: "yamilevaron@gmail.com"
            }
        },
        posts: {
            1: {
                id: 1,
                content: "This app is great!",
                authorId: 11
            },
            2: {
                id: 2,
                content: "Who wants to hang out?",
                authorId: 12
            }
        },
        comments: {
            1: {
                id: 1,
                content: "I'm down",
                authorId: 11
            },
            2: {
                id: 2,
                content: "Yes! I also love it",
                authorId: 13
            }
        },
        likes: {
            1: {
                id: 1,
                postId: 1,
                authorId: 13
            },
            2: {
                id: 2,
                postId: 2,
                authorId: 13
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["incorrect username or password"],
        postForm: ["The post cannot be empty"],
        commentForm: ["The comment cannot be empty"]
    },
    session: { currentUserId: 11 }
}

```