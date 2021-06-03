## `Users`
| column name       | data type | details                       |
|-------------------|-----------|-------------------------------|
| `id`              | integer   | not null, primary key         |
| `fname`           | string    | not null                      |
| `lname`           | string    | not null                      |
| `email`           | string    | not null, indexed, unique.    |
| `password_digest` | string    | not null                      |
| `session_token`   | string    | not null, indexed, unique     |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |
+ index on `email, unique: true` 
+ index on `session_token, unique: true`
---
## `Trails`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `name`           | string    | not null, indexed, unique      |
| `description`    | text      |                                |
| `distance`       | float     | not null                       |
| `elevation_gain` | integer   | not null                       |
| `difficulty`     | string    | not null                       |
| `park_id`        | integer   | not null, indexed, foreign key |
| `route_type`     | string    | not null                       |
| `lat`            | float     | not null                       |
| `lon`            | float     | not null                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |
+ index on `park_id` 
+ `park_id` references `parks`
---
## `Parks`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary key              |
| `name`        | string    | not null                           |
| `description` | text      |                                    |
| `acreage`     | integer   | not null                           |
| `contact`     | integer   | not null                           |
| `lat`         | float     | not null                           |
| `lon`         | float     | not null                           |
| `park_type`   | string    | not null                           |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |
---
## `Photos`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary key              |
| `user_id`     | integer   | not null, indexed, foreign key     |
| `trail_id`    | integer   | not null, indexed, foreign key     |
| `caption`     | string    | not null                           |             
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |
+ index on `trail_id`
+ `trail_id` references `trails`
+ index on `user_id` 
+ `user_id` references `users`

---
## `Reviews`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary key              |
| `user_id`     | integer   | not null, indexed, foreign key     |
| `trail_id`    | integer   | not null, indexed, foreign key     |
| `rating`      | integer   | not null                           |
| `text`        | text      | not null                           |
| `date`        | date      | not null                           |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |
+ index on `user_id`
+ `user_id` references `users`
+ index on `trail_id`
+ `trail_id` references `trails`