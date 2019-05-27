## Frontend Routes

+ `/`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/tracks`
  + `TrackIndex` - featured tracks
    + `TrackItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `TrackIndex` - own tracks
  + `TrackFeed` - tracks from followed users
    + `TrackIndexItem`
+ `/tracks/new`
  + `TrackForm`
+ `/tracks/:trackId`
  + `TrackShow`
  + `CommentIndex`
    + `CommentIndexItem`
      + `CommentEdit`
  + `CommentNew`
+ `/tracks/:trackId/edit`
  + `TrackForm`