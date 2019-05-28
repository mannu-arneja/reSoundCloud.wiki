# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `gender`          | string    |                           |
| `location`        | string    |                           |
| `bio`             | text      |                           |
| `age`             | integer   |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `tracks`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `url`                | string    | not null                       |
| `title`              | string    | not null                       |
| `description`        | string    |                                |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+  foreign_key: author_id references `users`
  
## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `text`            | integer   | not null,                      |  
| `track_id`        | integer   | not null                       |
| `track_time`      | time      |                                |     
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ foreign_key: user_id references `users`
+ foreign_key: track_id references `tracks`

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `track_id`        | integer   | not null, indexed, foreign key |     
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ foreign_key: user_id references `users`
+ foreign_key: track_id references `tracks`

## `follows`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `follower_id`     | integer   | not null, indexed, foreign key |
| `followed_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ foreign_key: follower_id references `users`
+ foreign_key: followed_id references `users`