## `Users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
### Foreign keys
+ index on `email, unique: true` 
+ index on `session_token, unique: true`
### Associations
+ has_many `reviews` association 
+ has_many `photos` association
+ has_many visited_trails association on `trails`
---
## `Trails`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `name`           | string    | not null, indexed, unique |
| `description`    | text      |                           |
| `distance`       | float     | not null                  |
| `elevation_gain` | integer   | not null                  |
| `difficulty`     | string    | not null                  |
| `park_id`        |           | not null, indexed         |
| `route_type`     | string    | not null                  |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |
### Foreign keys
+ foreign key `park_id, indexed`, references `parks`
### Associations
+ belongs_to `parks` association
+ has_many visitors association on `users`
+ has_many `reviews` association
---
## `Parks`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `description` | text      |                       |
| `acreage`     | integer   | not null              |
| `contact`     | integer   | not null              |
| `park_type`   | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
### Associations
+ has_many `trails` association
---
## `Photos`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed     |
| `trail_id`    | integer   | not null, indexed     |
| `caption`     | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
### Foreign keys
+ foreign key `trail_id, indexed`, references `trails`
+ foreign key `user_id, indexed`, references `users`
### Associations
+ belongs_to `users` association
+ belongs_to `trails` association
---
## `Reviews`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed     |
| `trail_id`    | integer   | not null              |
| `rating`      | integer   | not null              |
| `text`        | text      | not null              |
| `date`        | date      | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
### Foreign keys
+ foreign key `user_id, indexed`, references `users`
+ foreign key `trail_id, indexed`, references `trails`
### Associations
+ belongs_to `users` association
+ belongs_to `trails` association