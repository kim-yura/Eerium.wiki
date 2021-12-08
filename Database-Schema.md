# Database Schema

### `users`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| full_name     | varchar   | not null                  |
| username      | varchar   | not null, unique          |
| password      | varchar   | not null                  |
| email         | varchar   | not null, unique          |
| created_at    | timestamp | not null                  |

### `stories`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| user_id       | int       | not null, foreign key     |
| title         | varchar   | not null                  |
| category      | varchar   |                           |
| content       | varchar   | not null                  |
| like_count    | varchar   | not null                  |
| created_at    | timestamp | not null                  |

* `user_id` references `users` table

### `comments`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| story_id      | int       | not null, foreign key     |
| user_id       | int       | not null, foreign key     |
| content       | varchar   | not null                  |
| like_count    | int       |                           |
| created_at    | timestamp | not null                  |

* `story_id` references `stories` table

* `user_id` references `users` table

### `likes`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| user_id       | int       | not null, unique          |
| comment_id    | int       | foreign key               |
| story_id      | int       | foreign key               |
| created_at    | timestamp | not null                  |

* `user_id` references `users` table

* `comment_id` references `comments` table

* `story_id` references `stories` table

### `follows`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| creator_id    | int       | not null, foreign key     |
| follower_id   | int       | not null, foreign key     |

* `creator_id` references `users` table

* `follower_id` references `users` table

https://dbdiagram.io/d/61afea158c901501c0e59846