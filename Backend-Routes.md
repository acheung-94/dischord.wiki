## HTML routes
- `GET /` - `StaticPagesController#index`

## API routes

### `users`
- `GET /api/users` - utilized for user search 
- `POST /api/users` - creates a new user
- `GET /api/users/:id` - retrieves a single user for session data

### `session`
- `POST /api/session` - creates a new session, logs in a user.
- `DELETE /api/session` - destroys session, logs out user.

### `servers`
- `POST /api/servers` - creates a new server
- `PATCH /api/servers/:id` - edits server info
- `DELETE /api/servers/:id` - deletes server
- `GET /api/servers/:id` - retrieves a server and its channelIds
- `GET /api/servers` - returns a list of servers the current user is a member of.

### `channels`
- `POST /api/channels` - creates a new channel
- `DELETE /api/channels/:id` - deletes a channel
- `PATCH /api/channels/:id` - edits a channel's info
- `GET /api/servers/:server_id/channels` - retrieves all the channels for a single server.

### `messages`
- `POST /api/messages` - creates a new message
- `DELETE /api/messages/:id` - deletes a message
- `PATCH /api/messages/:id` - edits a message
- `GET /api/channels/:channel_id/messages` - gets all of a channel's messages *via Action Cable*

### `friendships`
- `POST /api/friendships` - creates a new friend request, default status of pending
- `PATCH /api/friendships/:id` - edits a friend request (for updating request status)
- `DELETE /api/friendships/:id` - destroys a friendship record. 
- `GET /api/friendships` - returns all of a user's accepted friends, pending in, pending out, and rejected requests.

### `memberships`
- `POST /api/memberships` - creates a new server invitation
- `PATCH /api/memberships/:id` - edits a server invite (again, for updating status)
- `GET /api/memberships` - returns all of a user's pending incoming memberships. 