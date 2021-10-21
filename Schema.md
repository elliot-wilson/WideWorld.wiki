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
| column name            | data type | details               |
|------------------------|-----------|-----------------------|
| id                     | integer   | not null, primary key |
| title                  | string    | not null              |
| summary                | text      | not null, limit: 280  |
| address                | string    | not null              |
| description            | text      | not null              |
| additional_information | text      | limit: 500            |
| official_website       | string    |                       |
| initial_author_id      | integer   | not null, indexed, foreign key     |
| created_at             | datetime  | not null              |
| updated_at             | datetime  | not null              |

* index on `initial_author_id`

## `location-editors`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| editor_id   | integer   | not null, foreign key |
| location_id | integer   | not null, foreign key |                     