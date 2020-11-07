# Postgres Database Schema
## `users`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`
## `portfolio`
| **column name** | **data type** | **details**                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `value`       | integer   | not null                       |
| `investor_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `investor_id` references `users`
* index on `investor_id`
## `pie`
| **column name**  | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `percentage`   | float     | not null                       |
| `portfolio_id` | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* `portfolio_id` references `portfolio`
* index on `portfolio_id`
## `stock`
| **column name**  | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `ticker`       | string    | not null, indexed, unique      |
| `name`         | string    | not null, indexed, unique      |
| `price`        | integer   | not null                       |
| `percentage`   | float     | not null                       |
| `portfolio_id` | integer   | not null, indexed, foreign key |
| `pie_id`       | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* `portfolio_id` references `portfolio`
* `pie_id` references `pie`
* index on `ticker, unique: true`
* index on `name, unique: true`
