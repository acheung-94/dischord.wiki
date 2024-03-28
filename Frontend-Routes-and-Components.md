## Frontend Routes & Components
- `/` - splash

- `/register` - New user form
  - `NewUserForm`

- `/login` - Log in form
  ` `LoginForm`

- `/channels/@me` - homepage
  - `FriendsIndex` - Displays all friends
  - `ChannelList` - Displays a list of channels that have `:userId` as owner.

- `/channels/@me/:channelId`
  - `ChannelItem` - Show component for a DM channel, displays messages
  -  `UserShow` - Show component for a user profile. 

- `/channels/:serverId/:channelId`
  - `ChannelList` - Displays a list of channel names in that server.
  - `MemberList` - Displays all member names, online & offline.
  - `MemberPreview` - Displays a selection of user's info in context of relationship to server. 
  - `ChannelItem` - Show page for a channel, displays messages
