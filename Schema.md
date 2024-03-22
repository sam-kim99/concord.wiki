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

## `messages`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| channel_id  | bigint    | not null, foreign_key |
| user_id     | bigint    | not null, foreign_key |
| content        | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
+ belongs to `user`
+ belongs to `channel`

## `friendships`

| column name  | data type | details                                     |
|--------------|-----------|---------------------------------------------|
| id           | bigint    | not null, primary key                       |
| sender_id    | bigint    | not null, foreign_key: { to_table: :users } |
| recipient_id | bigint    | not null, foreign_key: { to_table: :users } |
| created_at   | datetime  | not null                                    |
| updated_at   | datetime  | not null                                    |
+ belongs to `sender`, referenced by `user_id`
+ belongs to `recipient`, referenced by `user_id`

## `servers`

| column name | data type | details                                     |
|-------------|-----------|---------------------------------------------|
| id          | bigint    | not null, primary key                       |
| owner_id    | bigint    | not null, foreign_key: { to_table: :users } |
| title       | string    | not null                                    |
| created_at  | datetime  | not null                                    |
| updated_at  | datetime  | not null                                    |
+ has many `channels`
+ belongs to `owner`, referenced by `user_id`
+ has many `memberships`

## `channels`

| column name | data type | details                                       |
|-------------|-----------|-----------------------------------------------|
| id          | bigint    | not null, primary key                         |
| title       | string    | not null                                      |
| owner_id    | bigint    | not null, foreign_key: { to_table: :users }   |
| server_id   | bigint    | not null                                      |
| created_at  | datetime  | not null                                      |
| updated_at  | datetime  | not null                                      |
+ belongs to `owner`, referenced by `user_id`
+ belongs to `server`
+ has many `messages`
+ has many `memberships`

## `memberships`

| column name     | data type | details                                                 |
|-----------------|-----------|---------------------------------------------------------|
| id              | bigint    | not null, primary key                                   |
| user_id         | bigint    | not null, foreign_key                                   |
| membership_type | string    | not null                                                |
| membership_id   | bigint    | not null, unique: { scope: :user_id, :membership_type } |
| created_at      | datetime  | not null                                                |
| updated_at      | datetime  | not null                                                |
+ belongs to `user`
+ belongs to `channel`
+ belongs to `server`