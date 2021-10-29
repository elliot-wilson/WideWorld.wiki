## `users`
|    column name    | datatype | details                   |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `email`           | string   | not null, indexed, unique |
| `username`        | string   | not null, indexed, unique |
| `password_digest` | string   | not null                  |
| `session_token`   | string   | not null, indexed, unique |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `locations`
|       column name        | data type | details                            |
|--------------------------|-----------|------------------------------------|
| `id`                     | integer   | not null, primary key              | 
| `title`                  | string    | not null, unque                    |
| `summary`                | text      | not null, limit: 280               |
| `address`                | string    | not null                           |
| `lat`                    | float     |                                    |
| `lng`                    | float     |                                    |
| `description`            | text      | not null                           |
| `additional_information` | text      | limit: 500                         |
| `official_website`       | string    |                                    |
| `initial_author_id`      | integer   | not null, indexed, foreign key     |
| `created_at`             | datetime  | not null                           |
| `updated_at`             | datetime  | not null                           |

* `initial_author_id` references `users`
* index on `initial_author_id`

## `location_editors`
|  column name  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `editor_id`   | integer   | not null, indexed, foreign key |
| `location_id` | integer   | not null, indexed, foreign key |    
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `editor_id` references `users`
* `location_id` references `locations`


## `location_visits`
|  column name  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `location_id` | integer   | not null, indexed, foreign key |
| `visitor_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |    

* `location_id` references `locations`
* `visitor_id` references `users`    

## `location_want_to_visits`
|  column name  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `location_id` | integer   | not null, indexed, foreign key |
| `visitor_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |  

* `location_id` references `locations`
* `visitor_id` references `users`    

## `user_location_lists`
|     column name     | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `title`             | string    | not null                       |
| `description`       | text      | not null, limit: 280           |
| `author_id`         | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |  

* `author_id` references `users`
* index on `author_id`, `[:author_id, :title], unique: true`

## `location_listings`

|  column name  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `location_id` | integer   | not null, indexed, foreign key |
| `list_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `location_id` references `locations`
* `list_id` references `user_location_lists`
* uniqueness validation on `[:location_id, :list_id]`