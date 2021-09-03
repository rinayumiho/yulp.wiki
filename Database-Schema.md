# Postgres Database Schema

## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `firstname`        | string    | not null |
| `lastname`        | string    | not null |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


* index on `username, unique, true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## reviews

| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | string    | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
| `stars`      | integer  | not null                  |
* `author_id` references `users`
* index on `author_id`
* `stars` in `[1, 2, 3, 4, 5]`

## usefuls & funnys & cools (3 tables seperately but share the same format)

| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `review_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* `review_id` references `reviews`
* index on `[:review_id, :user_id], unique: true`

## restaurants

| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`     | string   | not null |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## saves

| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `saver_id`   | integer   | not null, indexed, foreign key |
| `restaurant_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `saver_id` references `users`
* `restaurant_id` references `restaurants`
* index on `saver_id`
* index on `restaurant_id`

