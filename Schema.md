# Postgres Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| username        | string    | not null, indexed, unique |
| image_url       | string    | can be null               |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
- index on `email, unique: true`
- index on `username, unique: true`
- index on `session_token, unique: true`
- user `has_many` servers (as owner)
- user `has_many` channels `through` servers (as owner)
- user `has_many` messages, dependent: :destroy

## `servers`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed, unique      |
| description | string    | not null                       |
| owner_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- index on `title, unique: true`
- server `belongs_to` user (owner_id)
- server `has_many` channels

## `channels`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed, unique      |
| is_private  | boolean   | not null                       |
| server_id   | integer   | not null, indexed, foreign key |
| owner_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- index on `title`
- index on `server_id`
- index on `owner_id`
- channel `belongs_to` server (server_id)
- channel `belongs_to` user (owner_id)
- channel `has_many` messages

## `messages`
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| body             | string    | not null              |
| author_id        | integer   | not null, indexed     |
| messageable_id   | integer   | not null, indexed     |
| messageable_type | string    | not null              |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |
- index on `author_id`
- index on `messageable_id`
- message `belongs_to` user (author_id)
- message `belongs_to` channel or direct_message (messageable_id)  
- Messages can either 'belong to' a server's channel (general chat) or a direct message (messageable_type).
- These associations will be done using a polymorphic association. A channel instance can access its messages via `@channel.messages` and a direct_message instance can access its direct messages via `@direct_message.messages`. The sender of each message will be distinguished by the message's `author_id`. 
```
class Message < ApplicationRecord
  belongs_to :messageable, polymorphic: true
end
```
```
class User < ApplicationRecord
  has_many :direct_messages, as: messageable
end
```
```
class Channel < ApplicationRecord
  has_many :messages, as: messageable
end
```

## `direct_messages`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |
- direct_message `has_many` members
- direct_message `has_many` messages

## `memberships`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, indexed     |
| joinable_id   | integer   | not null, indexed     |
| joinable_type | string    | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |
- Memberships is a joins table that sets up many-to-many relationships between users & channels/direct messages (`joinable_id & joinable_type`).
- index on `user_id`
- index on `joinable_id`
- index on `[user_id, joinable_id, joinable_type], unique: true`
  * a user cannot join a channel or direct_message more than once.
- membership `belongs_to` user (user_id)
- user `has_many` memberships
- direct_message `has_many` members (2 max.)
- channel `has_many` members
- These associations will be done using a polymorphic association. A channel instance can access its members via `@channel.memberships` and a direct_message instance can access its members via `@direct_message.memberships`.

***

# Bonus:

## `channels`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed, unique      |
| voice       | boolean   | not null                       |
| server_id   | integer   | not null, indexed, foreign key |
| owner_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- In channel create form, prompt user if channel is a voice channel.
- Voice channels will not have a main chat area but will have voice communication functionality (open mic, no push to talk).