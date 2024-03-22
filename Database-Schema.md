## Database Schema

## `users`
| **column name**     | **data type** | **details**                   |   |   |
|-----------------|-----------|---------------------------|---|---|
| `id`              | integer   | not null, primary key     |   |   |
| `username`       | string    | not null, indexed, unique |   |   |
| `email`           | string    | not null, indexed, unique |   |   |
| `password_digest` | string    | not null                  |   |   |
| `session_token`   | string    | not null, indexed                  |   |   |

- index on `username`, `session_token`, and `email`, `uniqueness: true`
- `has_many :servers`
- `has_many :messages`
- `has_many :friends`

## `servers`
| **column name**     | **data type** | **details**                   |   |   |
|-----------------|-----------|---------------------------|---|---|
| `id`              | integer   | not null, primary key     |   |   |
| `owner_id`       | string    | not null, indexed, foreign key |   |   |
| `name`           | string    | not null, indexed, unique |   |   |
- index on `owner_id` and `name`, `uniqueness: true`
- foreign key `owner_id` references `users`
- `has_many :channels`
- `has_many :messages through :channels`
- `has_many :members`
- `belongs_to :owner`

## `channels`
| **column name**     | **data type** | **details**                   |   |   |
|-----------------|-----------|---------------------------|---|---|
| `id`              | integer   | not null, primary key     |   |   |
| `name`       | string    | not null, indexed, unique |   |   |
| `server_id`           | integer    | not null, indexed, unique, foreign key |   |   |
- foreign key `server_id` references `servers`
- index on `name`
- `has_many :messages`
- `has_one :owner through :owner` ?

## `messages`
| **column name**     | **data type** | **details**                   |   |   |
|-----------------|-----------|---------------------------|---|---|
| `id`              | integer   | not null, primary key     |   |   |
| `contents`       | text    | not null |   |   |
| `channel_id`           | integer    | not null, indexed, unique, foreign key |   |   |
| `user_id`           | integer    | not null, indexed, unique, foreign key |   |   |
- index on `channel_id` and `user_id`, `uniqueness: true`
- foreign key `channel_id` references `channels`
- foreign key `user_id` references `users`
- `belongs_to :channel`
- `belongs_to :user`