# Routes 
## HTML 
+ `GET /` `StaticPagesController#root`

## Api Endpoints
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - fetches user information for rendering show page
+ `PATCH /api/users/:id` - edit user info
+ `GET /api/users` - used to fetch friends and potential friends

## User-profiles
+ `POST /api/profiles` -add a piece of information to user profile
+ `PATCH /api/profiles/:profile_id`
+ `DELETE /api/profiles/:profile_id`

## Session
+ `POST /api/session` - login
+ `DELETE /api/session` - logout

## Friending
+ `POST /api/friends` - add friend, will hit on accepting of friend request
+ `DELETE /api/friends/:id` - remove friend
+ `POST /api/friend_requests` - send request to a user
+ `PATCH /api/friend_request/:id` - used to change status of request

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
