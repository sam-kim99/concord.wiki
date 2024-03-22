# Postgres Database Schema

## `users`


| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
+ has_many `messages`
+ has_many `friends` `through: :friendships`
+ has_many `channels` and `servers` `through: :memberships`

## `messages`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| channel_id  | bigint    | not null, foreign_key |
| user_id     | bigint    | not null, foreign_key |
| body        | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
+ belongs_to `user`
+ belongs_to `channel`

## `friendships`

| column name  | data type | details                                     |
|--------------|-----------|---------------------------------------------|
| id           | bigint    | not null, primary key                       |
| sender_id    | bigint    | not null, foreign_key: { to_table: :users } |
| recipient_id | bigint    | not null, foreign_key: { to_table: :users } |
| created_at   | datetime  | not null                                    |
| updated_at   | datetime  | not null                                    |
+ belongs_to `sender`, referenced by `user_id`
+ belongs_to `recipient`, referenced by `user_id`

## `servers`

| column name | data type | details                                     |
|-------------|-----------|---------------------------------------------|
| id          | bigint    | not null, primary key                       |
| owner_id    | bigint    | not null, foreign_key: { to_table: :users } |
| title       | string    | not null                                    |
| created_at  | datetime  | not null                                    |
| updated_at  | datetime  | not null                                    |
+ has_many `channels`
+ belongs_to `owner`, referenced by `user_id`
+ has_many `memberships`

## `channels`

| column name | data type | details                                       |
|-------------|-----------|-----------------------------------------------|
| id          | bigint    | not null, primary key                         |
| title       | string    | not null                                      |
| owner_id    | bigint    | not null, foreign_key: { to_table: :users }   |
| server_id   | bigint    | not null                                      |
| created_at  | datetime  | not null                                      |
| updated_at  | datetime  | not null                                      |
+ belongs_to `owner`, referenced by `user_id`
+ belongs_to `server`
+ has_many `messages`
+ has_many `memberships`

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