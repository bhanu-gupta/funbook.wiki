# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |  
| `last_name`       | string    | not null                  | 
| `gender`          | string    | not null                  |  
| `birthday`        | date      | not null                  | 
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `posts`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | text      | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ `user_id` references `users`
  
## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `author_id`       | integer   | not null, indexed, foreign key |
| `post_id`         | integer   | not null, indexed, foreign key | 
| `parent_id`       | integer   | not null, indexed, foreign key | 
| `body`            | text      | not null                       |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`  
+ `parent_id` references `comments`
+ `post_id` references `posts`

## `friends`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `requester_id`       | integer   | not null, indexed              |
| `receiver_id`        | integer   | not null, indexed              |
| `status`             | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `requester_id` references `users`
+ `receiver_id` references `users`
+ `status` default: PENDING others: REMOVED, ACCEPTED

## `photos`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `author_id`          | integer   | not null, indexed              |
| `album_id`           | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ `album_id` references `albums`

## `albums`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `author_id`          | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`