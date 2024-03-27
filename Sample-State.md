```js
{
    entities: {
        servers: {
            1: {
                id: 1,
                serverName: `chords are cool`,
                ownerId: 2,
                memberIds: [1,2]
            },
            2: {
                id: 2,
                name: `arpeggios are cooler`,
                ownerId: 1,
                memberIds: []
            }
        },
        channels: {
            1: {
                id: 1,
                channelName: 'general',
                serverId: 1,
                type: 1
            }
            2: {
                id: 2,
                channelName: 'memes only'
                serverId: 2,
                type: 1
            }
        },
        users: {
            1: {
                id: 1,
                username: 'notacat',
                email: 'notacat@hotmail.com',
                serverIds: [1]
            },
            2: {
                id: 2,
                username: 'alsonotacat',
                email: 'notacat2@hotmail.com',
                serverIds: []
            }
        },
        messages: {
            1: {
                id: 1,
                authorId: 2,
                channelId: 1,
                contents: 'who invited me'
            },
            2: {
                id: 2,
                authorId: 1,
                channelid: 1,
                contents: 'not me'
            }
        },
        friendRequests: {
            1: {
                id: 1,
                senderId: 1,
                recipientId: 2,
                status: 'pending'
            }
        },
        serverInvitations: {
            1: {
                id: 1,
                recipientId: 2,
                serverId: 2,
                status: 'rejected'
            }
            2: {
                id: 2,
                recipientId: 2,
                serverId: 1,
                status: 'accepted'
            }
        }
    },
    ui: {
        online: [1],
        offline: [2],
        modalOpen: false
    },
    errors:{
        login: ['incorrect username/password combination'],
        userSearch: ['cannot find a user with a username of ____']
    }

}


```