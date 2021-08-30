```
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "Yummy! I like it!",
        author_id: 2,
        stars: 4,
      },
      2: {
        id: 2,
        body: "I don't recommond it because it's pricy",
        author_id: 1,
        stars: 1,
      }
    },
    users: {
      1: {
        id: 1,
        username: "aaaa",
        email: "aaa@AAA.com",
      },
      2: {
        id: 2,
        username: "bbb",
        email: "bbb@BBB.com",
      }
    },
    usefuls: {
      1: {
        id: 1,
        user_id: 3
        review_id: 2
      }, 
    },
    funnys: {
      3: {
        id: 3,
        user_id: 1
        review_id: 1
      }, 
    },
    cools: {
      2: {
        id: 4,
        user_id: 2
        review_id: 3
      }, 
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    ReviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 2 }
}