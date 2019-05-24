**HTML**

* GET / StaticPagesController#root

**API Endpoints**

**users**
* GET /api/users/:user_id - returns the user information - basic info, timeline posts, recent friends, recent photos
* POST /api/users - sign up
* DELETE /api/users - delete fb account

**session**
* POST /api/session - sign in
* DELETE /api/session - logout

**posts**
* GET /api/users/:user_id/posts - get the posts of the user by user id
* GET /api/posts/:post_id - show the details of a                          particular post
* POST /api/posts - create a new post
* PATCH /api/posts/:post_id - update a post
* DELETE /api/posts/:post_id - delete a post


**comments**
* GET /api/posts/:post_id/comments - get the comments of a post
* POST /api/comments - create a new comment
* PATCH /api/comments/:comment_id - update a comment
* DELETE /api/comments/:comment_id- delete a comment