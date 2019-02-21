_**Database Schema for Robynhood**_

`Users`

| **column name**   |**data type**  | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed         |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |

* index on `username, unique: true`
* index on `session_token, unique: true`


`Companies`

| **column name**  | **data type** | **details **              |
|------------------|---------------|---------------------------|
| `id`             | integer       | not null, primary key     |
| `symbol`         | string        | not null, indexed, unique |
| `company`        | string        | not null                  |

* index on `symbol, unique: true`

`Trades`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `user_id`       | integer       | not null, indexed     |
| `stock_id`      | integer       | not null, indexed     |
| `price`         | float         | not null              |
| `share_qty`     | integer       | not null              |
| `order_type`    | string        | not null              |

* `user_id` references `users`
* `stock_id` references `stocks`
* index on `user_id`
* index on `stock_id`

`Holdings`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `user_id`       | integer       | not null, indexed     |
| `stock_id`      | integer       | not null, indexed     |

* `user_id` references `users`
* `stock_id` references `stocks`
* index on `user_id`
* index on `stock_id`
