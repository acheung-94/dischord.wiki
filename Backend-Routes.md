## HTML routes
- `GET /` - `StaticPagesController#index`

## API routes

### `users`
- `GET /api/users` - retrieves all users in the database & their associated `serverIds`. 
- `POST /api/users` - creates a new user
- `GET /api/users/:userId` - retrieves a single user

### `servers`
- `POST /api/servers` - creates a new server
- `PATCH /api/servers/:serverId` - edits server info
- `DELETE /api/servers/:serverId` - deletes server
- `GET /api/servers/:serverId` - retrieves a server and its channels

### `channels`
- `POST /api/channels` - creates a new channel
- `DELETE /api/channels/:channelId` - deletes a channel
- `PATCH /api/channels/:channelId` - edits a channel's info
- `GET /api/channels/:channelId` - retrieves a channel & its messages

### `messages`
- `POST /api/messages` - creates a new message
- `DELETE /api/messages/:messageId` - deletes a message
- `PATCH /api/messages/:messageId` - edits a message

### `friend_requests`
- `POST /api/friend_requests` - creates a new friend request, default status of pending
- `PATCH /api/friend_requests/:requestId` - edits a friend request (for updating request status)

### `server_invitations`
- `POST /api/server_invitations` - creates a new server invitation
- `PATCH /api/server_invitations/:inviteId` - edits a server invite (again, for updating status)