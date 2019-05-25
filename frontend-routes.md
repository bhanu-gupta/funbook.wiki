## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `FeedIndex` if signed in
     + `ProfileMenu`
     + `Posts`
  + `SessionForm` if not signed in
+ `/:username`
  + `ProfileHeader`
     + `ProfilePic`
     + `ProfileNav`
  + `ProfileInfo`
     + `Intro`
     + `PhotoIndex`
     + `FriendIndex`
  + `Posts`
     + `PostForm`
     + `PostIndex`
         + `PostsIndexItem`
            + `PostDescription`
            + `PostCommentsIndex`
            + `PostCommentForm`