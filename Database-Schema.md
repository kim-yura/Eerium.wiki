# Database Schema

![Database Schema Visual](https://i.imgur.com/wtAWBnu.jpg)

### `users`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| username      | varchar   | not null, unique          |
| hashedPassword      | varchar   | not null                  |
| email         | varchar   | not null, unique          |
| createdAt    | timestamp | not null                  |

### `stories`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| userId       | int       | not null, foreign key     |
| title         | varchar   | not null                  |
| category      | varchar   |                           |
| content       | varchar   | not null                  |
| likeCount    | varchar   | not null                  |
| createdAt    | timestamp | not null                  |

* `userId` references `users` table

### `comments`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| storyId      | int       | not null, foreign key     |
| userId       | int       | not null, foreign key     |
| content       | varchar   | not null                  |
| likeCount    | int       |                           |
| createdAt    | timestamp | not null                  |

* `storyId` references `stories` table

* `userId` references `users` table

### `likes`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| userId       | int       | not null, unique          |
| commentId    | int       | foreign key               |
| storyId      | int       | foreign key               |
| createdAt    | timestamp | not null                  |

* `userId` references `users` table

* `commentId` references `comments` table

* `storyId` references `stories` table

### `follows`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| creatorId    | int       | not null, foreign key     |
| followerId   | int       | not null, foreign key     |

* `creatorId` references `users` table

* `followerId` references `users` table

https://dbdiagram.io/d/61afea158c901501c0e59846