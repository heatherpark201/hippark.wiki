# Postgres Database Schema

## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `email`           |  string   | not null, indexed, unique |
| `phone_number`    |  integer  | not null, indexed, unique |
| `first_name`      |  string   | not null                  |
| `last_name`       |  string   | not null                  |
| `date_of_birth`   |  string   | not null                  |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `email, phone_number, session_token, unique: true`
- `has_many listings`
- `has_many reservations`
- `has_many reviews`

## `spots`

| column name     | data type | details                        |
| :-----------    | :-------: | :----------------------------- |
| `id`            |  integer  | not null, primary key          |
| `title`         |  string   | not null, indexed, unique      |
| `host_id`       |  integer  | not null, indexed, foreign key |
| `description`   |  string   | not null                       |
| `street_address`|  string   | not null                       |
| `city`          |  string   | not null, indexed              |
| `state`         |  string   | not null, indexed              |
| `zip_code`      |  string   | not null, indexed              |
| `country`       |  string   | not null, indexed              |
| `region`        |  string   | not null, indexed              |
| `listing_type`  |  string   | not null                       |
| `max_guests`    |  integer  | not null                       |
| `price`         |  integer  | not null                       |
| `is_live`       |  boolean  | not null, default false        |
| `lat`           |  float    | not null                       |
| `lng`           |  float    | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

- index on `host, title, unique: true`
- index on `city, state, zip_code, country, region`
- `host_id` references `users`
- `belongs_to host`
- `has_many $reviews`


## `reservations`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `renter_id`  |  integer  | not null, indexed, foreign key |
| `listing_id` |  integer  | not null, indexed, foreign key |
| `num_guests` |  integer  | not null                       |
| `start_date` |  datetime | not null                       |
| `end_date`   |  datetime | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `renter_id` references `users`
- `spot_id` references `spots`
- index on `renter_id, spot_id`


## `reviews`

| column name      | data type | details                         |
| :-----------     | :-------: | :-------------------------------|
| `id`             |  integer  | not null, primary key           |
| `reviewer_id`    | integer   | not null, indexed, foreign key  |
| `spot_id`     | integer   | not null, indexed, foreign key  |
| `title`          | string    | not null                        |
| `description`    | text      | not null                        |
| `recommends`     | boolean   | not null                        |
| `rating`         | string    | not null                        |
| `created_at`     | datetime  | not null                        |
| `updated_at`     | datetime  | not null                        |


- `reviewer_id` references `users`
- `spot_id` references `spots`
- index on `reviewer_id, spot_id`
