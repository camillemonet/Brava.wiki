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

## `routes`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| location_points | array | not null |
| total_distance | integer | not null |
| user_id | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `workouts`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| duration | integer | not null |
| type | string | not null | 
| route_id | integer | indexed |
| user_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |