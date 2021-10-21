## `users`
| column name     | datatype | details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| email           | string   | not null, indexed, unique |
| username        | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `locations`
| column name            | data type | details                            |
|------------------------|-----------|------------------------------------|
| id                     | integer   | not null, primary key              | 
| title                  | string    | not null                           |
| summary                | text      | not null, limit: 280               |
| address                | string    | not null                           |
| description            | text      | not null                           |
| additional_information | text      | limit: 500                         |
| official_website       | string    |                                    |
| initial_author_id      | integer   | not null, indexed, foreign key     |
| created_at             | datetime  | not null                           |
| updated_at             | datetime  | not null                           |

* `initial_author_id` references `users`
* index on `initial_author_id`

## `location-editors`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| editor_id   | integer   | not null, indexed, foreign key |
| location_id | integer   | not null, indexed, foreign key |    
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `editor_id` references `users`
* `location_id` references `location`
* Big picture: This table will allow a location page to display a list of all users who have contributed wiki-style to the location description.               