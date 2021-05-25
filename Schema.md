| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| fname           | string    | not null                  |
| lname           | string    | not null                  |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |