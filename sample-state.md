{
  entities: {
    users: {
      10: {
        id: 16,
        username: "cookie_monster",
        email: "cookie_monster@gmail.com",
        phone: null,
        first_name: "Cookie",
        last_name: "Monster",
        gender: "Male",
        birthday: "12/05/2000",
        profile_pic_id: 2,
        cover_pic_id: 6,
        own_post_ids: [1, 3], // My posts on my wall
        friend_post_ids: [], // Friends posts on my wall
        friend_ids: [16, 20, 24],
        received_friend_ids: [], //User ids of friend requests received but pending
        sent_friend_ids: [10, 12, 30], //User ids of friend requests sent but not accepted
      },
      16: {
        id: 16,
        username: "pokemon.monster.124",
        email: null,
        phone: "+1 4845393923",
        first_name: "Pokemon",
        last_name: "Monster",
        gender: "Male",
        birthday: "01/07/1950",
        profile_pic_id: null,
        cover_pic_id: null,
        own_post_ids: [], // My posts on my wall
        friend_post_ids: [100, 120], // Friends posts on my wall
        friend_ids: [50],
        received_friend_ids: [10], //User ids of friend requests received but not accepted or removed
        sent_friend_ids: [12], //User ids of friend requests sent but not accepted
      },
    },
    posts: {
      1: {
        id: 1,
        body: "Travelling to Disneyland",
        author_id: 11,
        timeline_user_id: 14,
        comments_ids: {30: {35, 54, 34: {80}}, 40: {45, 70}}
      },
      2: {
         id: 1,
        body: "Must watch Game of Thrones",
        author_id: 13,
        timeline_user_id: 18,
        comments_ids: {}
      },
    },
    comments: {
      12: {
        author_id: 2,
        post_id: 4,
        body: "Lovely picture",
        parent_comment_id: 4,
        sub_comment_ids: [20, 40, 30] 
      },
      20: {
        author_id: 2,
        post_id: 4,
        body: "Lovely picture",
        parent_comment_id: 4,
        sub_comment_ids: [20, 40, 30] 
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post body cannot be blank"],
  },
  session: { currentUserId: 25 }
}