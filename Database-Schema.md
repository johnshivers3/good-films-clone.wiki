# **Database Schema**

## `users`

| column name     | data type | details                         |
|-----------------|-----------|---------------------------------|
| id              | integer         | not null, primary key     |
| firstName       | integer         | not null,                 |
| lastName        | integer         | not null,                 |
| email           | string          | not null, unique          |
| created_at      | datetime        | not null                  |
| updated-at      | datetime        | not null                  |
| hashedPassword  | string.binary   | not null                  |

## `movies`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| description | string    | not null,             |
| director    | string    | not null,             |
| genre       | string    | not null,             |
| actors      | string    | not null,             |
| releaseDate | datetime  | not null,             |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

## `reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| userId        | integer   | not null, foreign key |
| rating        | integer   | not null,             |
| movieId       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `movieId` references `movies` table

## `collections`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null                       |
| userId        | integer   | not null, foreign key          |
| created_at    | datetime  | not null                       |
| updated-at    | datetime  | not null                       |

* `userId` references `users` table
## `moviesCollections`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| movieID       | integer   | not null, foreign key |
| collectionID  | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `collectionId` references `collections` table
* `movieId` references `movies` table

