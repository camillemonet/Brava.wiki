# Postgres Database Schema

## `users`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `routes`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| total_distance | integer | not null |
| user_id | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `user_id` references `users`
* index on `user_id`

## `locations`
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| latitude | decimal | not null |
| longitude | decimal | not null |
| route_id | integer | not null, indexed |
| order | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* 'route_id' references 'routes'
* index on 'route_id'

## `workouts`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| duration | integer | not null |
| type | string | not null | 
| route_id | integer | indexed |
| user_id | integer | not null, indexed |
| elevation | integer |  |
| title | string | not null |
| description | text |  |
| run_type | string |  |
| date_completed | datetime | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `user_id` references `users`
* `route_id` references `routes`
* index on `user_id, unique: true`
* index on `route_id, unique: true`