## Frontend Routes & Components
- `/` - splash
- `/current_user` - root
  - `FriendsIndex` - Displays all friends
  - `ChannelList` - Displays a list of Direct Messages (channels with a type of DM or GROUP_DM)

- `/current_user/channels/:channelId`
  - `ChannelItem` - Show page for a DM channel, displays messages 

- `/servers/:serverId`
  - `ChannelList` - Displays all channels in a server
  - `MemberList` - Displays all members of a server, online & offline.
  - `MemberModal` - Displays a selection of user's info in context of relationship to server. 

- `/:serverId/channels/:channelId`
  - `ChannelItem` - Show page for a channel, displays messages