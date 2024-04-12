## Frontend Routes & Components
- `/` - splash

- `/register` - New user form
  - `Form`

- `/login` - Log in form
  - `Form`

- `/channels/@me` - homepage
  - `FriendsList` - Displays all friends - toggle between accepted/pending/rejected.
  - `ServerInvites` - Incoming server invitations.
  - `UserProfile` - A show page for each of your friends.
  - `SearchModal` - Add Friend button brings up a search modal where you can find other users to add.
  - `ServerList` - Lists all of the servers you're a member of.
 
- `/channels/:serverId/:channelId`
  - `ChannelList` - Displays a list of channel names in that server.
  - `MemberList` - Displays all member names, online & offline.
  - `MemberPreview` - Displays a selection of member's info. 
  - `MessageList` - Messages within that channel.
  - `ServerControls` - Invite friends, edit the server name or icon, and leave the server. 
