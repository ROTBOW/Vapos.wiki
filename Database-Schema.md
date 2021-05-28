# Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* Index on `username`, unique: true
* Index on `email`, unique: true
* Index on `session_token`, unique: true

## `games`
| Column Name | data type | Details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `title`       | string    | not null, indexed, unique |
| `description` | text      | not null                  |
| `cost`        | integer   | not null                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |
* Index on `title`, unique: true

## `users_games`
| Column Name | data type | Details                 |
|-------------|-----------|-------------------------|
| `id`          | integer   | not null, primary key   |
| `user_id`     | integer   | not null, indexed       |
| `game_id`     | integer   | not null, indexed       |
| `owned`       | boolean   | not null, default: false|
* Index on [user_id, game_id]
* `user_id` is a foreign key, points to `users` table
* `game_id` is a foreign key, points to `games` table
* This is a joins table

## `users_cart`
| Column Name | data type |        Details        |
|:-----------:|:---------:|:---------------------:|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed     |
| `game_id`     | integer   | not null, indexed     |
* Index on [user_id, game_id]
* `user_id` is a foreign key, points to `users` table
* `game_id` is a foreign key, points to `games` table
* This is a joins table