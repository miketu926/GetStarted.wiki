## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `projects`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `project`            | string    | not null, indexed              |
| `description`        | string    | not null                       |
| `category`           | string    | not null                       |
| `location`           | string    | not null                       |
| `goal_amt`           | integer   | not null                       |
| `funded_amt`         | integer   | not null                       |
| `duration_days`      | integer   | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on project
+ `user_id` references `users`
+ index on `user_id`

## `payment_info`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `cc_num`             | integer   | not null, indexed              |
| `cardholder`         | string    | not null                       |
| `expiration`         | integer   | not null                       |
| `security_code`      | integer   | not null                       |
| `zip`                | integer   | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on cc_num
+ `user_id` references `users`
+ index on `user_id`

## `transactions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `transaction_amt`    | integer   | not null                       |
| `project_id`         | integer   | not null, indexed, foreign key |
| `payment_info_id`    | integer   | not null, indexed, foreign key |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `project_id` references `projects`
+ `payment_info_id` references `payment_info`