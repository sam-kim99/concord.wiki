# Postgres Database Schema

## `users`

| Column Name     | Data Type | Constraints  |
|-----------------|-----------|--------------|
| id              | integer   | Primary Key  |
| username        | string    | Not Null     |
| email           | string    | Not Null     |
| password_digest | string    | Not Null     |
| created_at      | datetime  | Not Null     |
| updated_at      | datetime  | Not Null     |
- has_many Memberships
- has_many Messages
- has_many DirectMessages (as sender)
- has_many Friendships
- has_many Servers (as owner)

## `servers`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | Primary Key  |
| name        | string    | Not Null     |
| owner_id    | integer   | Foreign Key, Not Null |
| created_at  | datetime  | Not Null     |
| updated_at  | datetime  | Not Null     |
- has_many Memberships
- has_many Channels
- belongs_to User (as owner)

## `memberships`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | Primary Key  |
| user_id     | integer   | Foreign Key  |
| server_id   | integer   | Foreign Key  |
| admin       | boolean   | Default: false |
| created_at  | datetime  | Not Null     |
| updated_at  | datetime  | Not Null     |
- belongs_to User
- belongs_to Server

## `channels`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | Primary Key  |
| name        | string    | Not Null     |
| server_id   | integer   | Foreign Key  |
| created_at  | datetime  | Not Null     |
| updated_at  | datetime  | Not Null     |
- belongs_to Server
- has_many Messages

## `messages`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | Primary Key  |
| user_id     | integer   | Foreign Key  |
| channel_id  | integer   | Foreign Key  |
| content     | text      | Not Null     |
| created_at  | datetime  | Not Null     |
| updated_at  | datetime  | Not Null     |
- belongs_to User
- belongs_to Channel

## `directmessages`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | Primary Key  |
| sender_id   | integer   | Foreign Key  |
| receiver_id | integer   | Foreign Key  |
| content     | text      | Not Null     |
| created_at  | datetime  | Not Null     |
| updated_at  | datetime  | Not Null     |
- belongs_to User (as sender)
- belongs_to User (as receiver)

## `friendships`
| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | integer   | Primary Key  |
| user_id     | integer   | Foreign Key  |
| friend_id   | integer   | Foreign Key  |
| created_at  | datetime  | Not Null     |
| updated_at  | datetime  | Not Null     |
- belongs_to User
- belongs_to User (as friend)