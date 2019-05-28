# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:user_id` - gets a users profile, displaying liked tracks, followed users, comments given
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `tracks`
+ `GET /api/tracks` - returns relevant tracks (filtered by `data`/`params`)
+ `GET /api/tracks/:id` - returns track
+ `POST /api/tracks` - upload a track
+ `PATCH /api/tracks/:id` - edit track info
+ `DELETE /api/tracks/:id` - remove a track

### `comments`
+ `GET /api/comments/:id` - returns all comments for a track
+ `POST /api/comments/:id` - post comment for a track
+ `PATCH /api/comments/:id` - edit comment
+ `DELETE /api/comments/:id` - delete comment

### `likes`
+ `POST /api/likes/:id` - like a track
+ `DELETE /api/likes/:id` - unlike a track