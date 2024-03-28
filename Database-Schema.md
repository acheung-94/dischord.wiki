## Database Schema

## `users`
| **column name**     | **data type** | **details**                   | 
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed         |

- index on `username`, `session_token`, and `email`, `uniqueness: true`
- `has_many :servers`
- `has_many :messages`
- `has_many :friends`

## `servers`
| **column name**     | **data type** | **details**                   |  
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     | 
| `owner_id`       | string    | not null, indexed, foreign key |
| `name`           | string    | not null, indexed, unique |
- index on `owner_id` and `name`, `uniqueness: true`
- foreign key `owner_id` references `users`
- `has_many :channels`
- `has_many :messages through :channels`
- `has_many :members`
- `belongs_to :owner`
- may have a `type` column to indicate if it is an inbox for one user, containing all DM channels, or a group server

## `channels`
| **column name**     | **data type** | **details**          |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`       | string    | not null, indexed, unique |
| `server_id`           | integer    | not null, indexed, unique, foreign key |
| `type` | integer | not null |
- foreign key `server_id` references `servers`
- `type` is an integer 0, 1, or 2.
  - 0 : DM
  - 1 : SERVER_TEXT
  - 2 : GROUP_DM
- index on `name`
- `has_many :messages`
- `has_one :owner through :owner` ?

## `messages`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `contents`       | text    | not null |
| `channel_id`           | integer    | not null, indexed, unique, foreign key |
| `user_id`           | integer    | not null, indexed, unique, foreign key |

- index on `channel_id` and `user_id`, `uniqueness: true`
- foreign key `channel_id` references `channels`
- foreign key `user_id` references `users`
- `belongs_to :channel`
- `belongs_to :user`

## `friend_requests`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `sender_id`           | integer    | not null, indexed, unique, foreign key |
| `recipient_id`           | integer    | not null, indexed, unique, foreign key |
| `status`           | text    | not null |
- joins table for friend requests
- `status` validates inclusion in `['pending', 'accepted', 'rejected']`
- `sender_id` and `recipient_id` reference `users`

## `server_invites`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `server_id`           | integer    | not null, indexed, unique, foreign key |
| `recipient_id`           | integer    | not null, indexed, unique, foreign key |
| `status`           | text    | not null |
- joins table for server invitations
- `status` validates inclusion in `['pending', 'accepted', 'rejected']`
- `recipient_id` references `users`
- `server_id` references `servers`


## -- Bonus Section --
## `user_roles`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `server_id`           | integer    | not null, indexed, unique, foreign key |
| `member_id`           | integer    | not null, indexed, unique, foreign key |
| `role_id`           |  integer    | not null, indexed, unique, foreign key |
- joins table for server roles
- `server_id` references `servers`
- `member_id` references `users`
- `role_id` references `roles`

## `roles`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `add_channel`           | boolean    | not null|
| `delete_messages`           |  boolean    | not null|
| `remove_user`           | boolean    | not null |
| `invite_user`           |  boolean    | not null|
| `edit_server`           |  boolean    | not null|
- a static table containing a set of roles