**HTML**

* GET / StaticPagesController#root

**API Endpoints**

**users**
* GET /api/users/:user_id - returns a particular user's basic information
* POST /api/users - sign up
* DELETE /api/users - delete fb account

**session**
* POST /api/session - sign in
* DELETE /api/session - logout

**posts**
* GET /api/posts - get the current user's posts which are to be shown for his news feed i.e his and his friend's posts
* GET /api/users/:user_id/posts - get the posts of a particular user i.e friend's timeline posts 
* GET /api/posts/:post_id - show the details of a particular post
* POST /api/posts - create a new post
* PATCH /api/posts/:post_id - update a post
* DELETE /api/posts/:post_id - delete a post


**comments**
* GET /api/posts/:post_id/comments - get the comments of a post
* POST /api/comments - create a new comment
* PATCH /api/comments/:comment_id - update a comment
* DELETE /api/comments/:comment_id- delete a comment

**friends**
* GET /api/friends - get the current users accepted friends
* POST /api/friends/:friend_id - create a new friend request
* PATCH /api/friends/:friend_id - accept a friend request
* DELETE /api/friends/:friend_id - delete/deny a friend request sent by another user

**photos**
* GET /api/users/:user_id/photos - get all photos of a particular user
* POST /api/photos/ - add a new photo for the current user
* DELETE /api/photos/:photo_id - delete a particular photo of the current user

**albums**
* GET /api/users/:user_id/albums - get all albums of a particular user with photos
* POST /api/albums/ - add a new album for the current user
* POST /api/photos/:photo_id/albums/:album_id - add/move a photo to a particular album for the current user
* DELETE /api/albums/:album_id - delete a particular album along with photos associated with it of the current user
* PATCH /api/albums/:album_id - update a particular album of the current user