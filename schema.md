# Database Schema

## `users`
| **column name**    | **data type**   | **details**               |
|:-------------------|:---------------:|:--------------------------|
| `id`               | integer         | not null, primary key     |
| `username`         | string          | not null, indexed, unique |
| `email`            | string          | not null, indexed, unique |
| `password_digest`  | string          | not null                  |
| `session_token`    | string          | not null, indexed, unique |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`


## `companies`
| **column name**   | **data type**   | **details**               |
|:------------------|:---------------:|:--------------------------|
| `id`              | integer         | not null, primary key     |
| `symbol`          | string          | not null, indexed, unique |
| `name`            | string          | not null                  |
| `about`           | text            | not null                  |
| `c_suite`         | string          | not null                  |
| `founded`         | string          | not null                  |
| `hq`              | string          | not null                  |
| `industry`        | string          | not null                  |
| `exchange`        | string          | not null                  |
| `products`        | string          | not null                  |
| `employees`       | integer         | not null                  |
| `valuation`       | integer         | not null                  |

+ index on `symbol, unique: true`

## `trades`
| **column name**  | **data type** | **details**                    |
|:-----------------|:-------------:|:-------------------------------|
| `id`             | integer       | not null, primary key          |
| `user_id`        | integer       | not null, indexed, foreign key |
| `company_id`     | integer       | not null, indexed, foreign key |
| `price`          | integer       | not null                       |
| `share_qty`      | integer       | not null                       |
| `order_type`     | string        | not null                       |

+ `user_id` references `users`
+ `company_id` references `companies`
+ index on `user_id`
+ index on `company_id`

## `holdings`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `user_id`       | integer       | not null, indexed     |
| `stock_id`      | integer       | not null, indexed     |
| `gold`          | integer       | not null, indexed     |

+ `user_id` references `users`
+ `company_id` references `stocks`
+ index on `user_id`
+ index on `company_id`
 
## `news`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `title`         | string        | not null              |
| `body`          | string        | not null              |
| `img_url`       | string        | not null              |
 
 
**note**: all tables will have a `created_at` and `updated_at` column