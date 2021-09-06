# Postgres Database Schema

## `businesses`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| website     | string    | not null              |
| phone       | string    | not null              |
| address     | string    | not null              |
| longitude   | float     | not null, indexed     |
| latitude    | float     | not null, indexed     |
| create_at   | datetime  | not null              |
| update_at   | datetime  | not null              |

* `business` has many `reviews`
* `business` has one `business_hour`

## `business_hours`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary key          |
| business_id    | integer   | not null, indexed, foreign key |
| monday_hour    | string    | not null                       |
| tuesday_hour   | string    | not null                       |
| wednesday_hour | string    | not null                       |
| thirsday_hour  | string    | not null                       |
| friday_hour    | string    | not null                       |
| saturday_hour  | string    | not null                       |
| sunday_hour    | string    | not null                       |

* `business_hour` belongs_to a `business`
* `business` has many `reviews`

## `users`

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


* `user` has many `reviews`
* `user` has many `usefuls/funnys/cools`

## `reviews`

| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | string    | not null                       |
| `user_id`   | integer   | not null, indexed, foreign key |
| `business_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
| `stars`      | integer  | not null                  |

* `review` belongs to a `user`
* `review` belongs to a `business`
* `review` has many `usefuls/funnys/cools`
* `stars` in `[1, 2, 3, 4, 5]`

## `usefuls/funnys/cools` (3 tables seperately but share the same format)

| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `review_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `useful/funny/cool` belongs to a `review`
* `useful/funny/cool` belongs to a `user`

## `saves` (join table)

| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`   | integer   | not null, indexed, foreign key |
| `business_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `save` belongs to a `user`
* `save` belongs to a `business`

