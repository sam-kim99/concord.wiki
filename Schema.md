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
- has many Friendships
- has many Servers (as owner)

## `servers`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | primary key  |
| name        | string    | not null     |
| owner_id    | integer   | foreign key, not null |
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
| owner_id    | integer   | foreign key  |
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |
- belongs to Server
- has many Messages
- channel will have owner_id if it is a DM between two friends

## `messages`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | primary key  |
| user_id     | integer   | foreign key  |
| channel_id  | integer   | foreign key  |
| content     | text      | not null     |
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |
- belongs to User
- belongs to Channel

## `friendships`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | primary key  |
| user_id     | integer   | foreign key  |
| friend_id   | integer   | foreign key  |
| status      | string    | default: 'pending'|
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |
- belongs to User (user_id & friend_id)