# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    |                           |
| `first_name`      | string    | not null                  |  
| `last_name`       | string    | not null                  | 
| `gender`          | string    | not null                  |  
| `birthday`        | date      | not null                  | 
| `mobile_number`   | date      |                           | 
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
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
+ index on `author_id`
  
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
+ index on `[:post_id, :author_id], unique: true`