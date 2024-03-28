# Postgres Database Schema

## `users`

| Column Name     | Data Type | Constraints  |
|-----------------|-----------|--------------|
| id              | integer   | primary key  |
| username        | string    | not null, indexed, unique     |
| email           | string    | not null, indexed, unique     |
| password_digest | string    | not null     |
| session_token   | string    | not null, indexed, unique
| created_at      | datetime  | not null     |
| updated_at      | datetime  | not null     |
- has many Memberships
- has many Messages
- has many DirectMessages (as sender)
- has many Friendships
- has many Servers (as owner)

## `servers`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | primary key  |
| name        | string    | not null     |
| owner_id    | integer   | foreign key, kot null |
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |
- has many Memberships
- has many Channels
- belongs to User (as owner)

## `memberships`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | primary key  |
| user_id     | integer   | foreign key  |
| server_id   | integer   | foreign key  |
| admin       | boolean   | default: false |
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |
- belongs to User
- belongs to Server

## `channels`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | primary key  |
| name        | string    | not null     |
| server_id   | integer   | foreign key  |
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |
- belongs to Server
- has many Messages

## `messages`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | primary key  |
| user_id     | integer   | foreign key  |
| channel_id  | integer   | foreign key  |
| content     | text      | not null     |
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |
- belongs_to User
- belongs_to Channel

## `directmessages`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | primary key  |
| sender_id   | integer   | foreign key  |
| receiver_id | integer   | foreign key  |
| content     | text      | not null     |
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |
- belongs to User (as sender)
- belongs to User (as receiver)

## `friendships`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | primary key  |
| user_id     | integer   | foreign key  |
| friend_id   | integer   | foreign key  |
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |
- belongs to User
- belongs to User (as friend)