# Routes 
## HTML 
+ `GET /` `StaticPagesController#root`

## Api Endpoints
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - fetches user information for rendering show page
+ `PATCH /api/users/:id` - edit user info

## Session
+ `POST /api/session` - login
+ `DELETE /api/session` - logout

## Friending
+ `POST /api/users/:id/friends/:recipient_id` - add friend, request sent to recipient from user 
+ `DELETE /api/users/:id/friends/:unfriend_id` - removes a friend, reject a friend request, or retract a friend request

## Posting
+ `GET /api/posts` - fetch index of post for wall or news feed
+ `GET /api/posts/:id` - shows a single post
+ `POST /api/users/:id/posts` - create a post to the user with id's wall
+ `DELETE /api/posts/:id` - deletes a post
+ `PATCH /api/posts/:id` - edit a post

## Commenting 
+ `POST /api/posts/:id/comments` - comments on a post
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comment/:id` - delete a comment

## Frontend Routes
+ `/login`
+ `/signup`
+ `/newsfeed`
+ `/users/userId`
+ `/posts`
+ `/post/postId`
