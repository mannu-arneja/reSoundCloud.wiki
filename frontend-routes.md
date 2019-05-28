## Frontend Routes

+ `/`
+ `/discover`  - explore/landing page
  + `TrackIndex` - featured tracks
    + `TrackItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `TrackIndex` - own tracks / tracks from followed users
    + `TrackIndexItem`
+ `/tracks/new`
  + `TrackForm`
+ `/tracks/:trackId`
  + `TrackShow`
  + `CommentIndex`
    + `CommentIndexItem`
      + `CommentEdit`
+ `/tracks/:trackId/edit`
  + `TrackForm`