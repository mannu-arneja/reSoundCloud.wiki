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
+ `GET /api/tracks/:id/comments` - returns all comments for a track
+ `POST /api/tracks/:id/comments` - post comment for a track
+ `PATCH /api/tracks/:id/:comment_id` - edit comment
+ `DELETE /api/tracks/:id/:comment_id` - delete comment

### `likes`
+ `POST /api/tracks/:track_id/likes` - like a track
+ `DELETE /api/tracks/:track_id/likes` - unlike a track