## **`users`**

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary         |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## **`restaurants`**
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `name`         | string    | not null              |
| `address`      | string    | not null              |
| `city`         | string    | not null indexed      |
| `state`        | string    | not null indexed      |
| `zip`          | integer   | not null indexed      |
| `capacity`     | integer   | not null              |
| `price`        | integer   | not null indexed      |
| `cuisine`      | string    | not null indexed      |
| `open_time`    | datetime  | not null              |
| `close_time`   | datetime  | not null              |
| `phone_number` | integer   | not null              |
| `description`  | text      | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

* index on `city, state, zip, price, cuisine`

## **`reservations`**
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary              |
| `restaurant_id` | integer   | not null, indexed, foreign key |
| `user_id`       | integer   | not null, indexed, foreign key |
| `party`         | integer   | not null                       |
| `time`          | datetime  | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* `restaurant_id` references `restaurants`
* `user_id` references `users`
* index on `[:restaurant_id, :user_id]`

## **`ratings`**
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary              |
| `restaurant_id` | integer   | not null, indexed, foreign key |
| `user_id`       | integer   | not null, indexed, foreign key |
| `overall`       | integer   | not null                       |
| `food`          | integer   | not null                       |
| `service`       | integer   | not null                       |
| `ambience`      | integer   | not null                       |
| `value`         | integer   | not null                       |
| `noise`         | string    | not null                       |
| `review`        | text      |                                |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* `restaurant_id` references `restaurants`
* `user_id` references `users`
* index on `[:restaurant_id, :user_id] unique: true`
* `review` is optional (Rate but don't have to Review)


## **`favorites`**
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary              |
| `restaurant_id` | integer   | not null, indexed, foreign key |
| `user_id`       | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* `restaurant_id` references `restaurants`
* `user_id` references `users`
* `users` can favorite/bookmark restaurants they love
