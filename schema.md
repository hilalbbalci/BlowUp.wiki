# Postgres Database Schema

## `users`

| **column name**   | **data type** | **details**               |
| ----------------- | ------------- | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on username, `unique: true`
* index on email, `unique: true`
* index on session_token, `unique: true`

## `photos`

| **column name**   | **data type** | **details**               |
| ----------------- | ------------- | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `user_id`         | integer       | not null, foreign key, indexed, unique |
| `title`           | string        | not null, indexed, unique |
| `description`     | string        | not null                  |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* user_id references users
* index on title
* index on[:user_id, :title], `unique: true`
* index on user_id 


## `likes`

| **column name**   | **data type** | **details**               |
| ----------------- | ------------- | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `liker_id`        | integer       | not null, foreign key, indexed, unique |
| `photo_id`        | integer       | not null, foreign key, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* liker_id references users
* photo_id references photos
* index on photo_id 
* index on [liker_id, photo_id], `unique: true` 


## `comments`

| **column name**   | **data type** | **details**               |
| ----------------- | ------------- | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `commenter_id`    | integer       | not null, foreign key, indexed, unique |
| `photo_id`        | integer       | not null, foreign key, indexed, unique |
| `comment`         | text          | not null                  |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* commenter_id references users
* photo_id references photos
* index on photo_id

## `follows`

| **column name**   | **data type** | **details**               |
| ----------------- | ------------- | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `follower_id`     | integer       | not null, foreign key, indexed, unique |
| `followed_id`     | integer       | not null, foreign key, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* follower_id references users
* followed_id references users
* index on [:follower_id, :followed_id], `unique: true`
* index on followed_id
* index on follower_id

