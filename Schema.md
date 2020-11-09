# Postgres Database Schema
## `users`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `buying_power`    | float     | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`
## `portfolio`
| **column name** | **data type** | **details**                        |
|-------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `portfolio_ name` | string    | not null                       |
| `value`           | float     | not null                       |
| `investor_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `investor_id` references `users`
* index on `investor_id`
## `pie`
| **column name**  | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `pie_name`     | string    | not null                       |
| `value`        | float     |                                |
| `percentage`   | float     |                                |
| `portfolio_id` | integer   | not null, indexed, foreign key |
| `stock_id`     | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* `portfolio_id` references `portfolio`
* `stock_id` references `stock`
* index on `portfolio_id`
* index on `stock_id`
## `stock`
| **column name**  | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `ticker`       | string    | not null, indexed, unique      |
| `name`         | string    | not null, indexed, unique      |
| `price`        | float     | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* `portfolio_id` references `portfolio`
* index on `ticker, unique: true`
* index on `name, unique: true`
## `holdings`
| **column name** | **data type** | **details**                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `quantity`    | float     | not null                       |
| `investor_id` | integer   | not null, indexed, foreign key |
| `stock_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `investor_id` references `users`
* `stock_id` references `stock`
* index on `investor_id`
* index on `stock_id`