```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "chris@guildboard.com",
        username: "chrisj",
        imageUrl: "somepath/tferg.png"
      },
      2: {
        id: 2,
        email: "demouser@guildboard.com",
        username: "demo_user",
        imageUrl: "somepath/surprisedpikachuface.png"
      },
      3: {
        id: 3,
        email: "testuser@example.com",
        username: "testuser"
      },
      7: {
        id: 7,
        email: "squirtle11@gmail.com",
        username: "squirtle11",
        imageUrl: "somepath/squirtlesquad.png"
      },
      9: {
        id: 9,
        email: "tonystark9@gmail.com",
        username: "ironman1",
        imageUrl: "somepath/ironman.png"
      },
      10: {
        id: 10,
        email: "elonmusk@spacex.com",
        username: "ElonMusk",
        imageUrl: "somepath/doge.png"
      }
    },
    servers: {
      1: {
        id: 1,
        title: "General",
        descipription: "This is a general server for all new users! Feel free to discuss anything here :)",
        ownerId: 1
      }, 
      2: {
        id: 2, 
        title: "Test Server",
        description: "Testing",
        ownerId: 3
      },
      3: {
        id: 3,
        title: "MCU Server",
        description: "Discuss all things related to the Marvel Cinematic Universe here!",
        ownerId: 9
      }
    },
    channels: {
      1: {
        id: 1,
        title: "general",
        isPrivate: false,
        serverId: 1,
        ownerId: 1
      },
      3: {
        id: 3,
        title: "general",
        isPrivate: false,
        serverId: 2,
        ownerId: 3
      },
      4: {
        id: 4,
        title: "general",
        isPrivate: false,
        serverId: 3,
        ownerId: 9
      },
      5: {
        id: 5,
        title: "Loki",
        isPrivate: false,
        serverId: 3,
        ownerId: 9
      }
    },
    messages: {
      1: {
        id: 1,
        body: "Welcome to GuildBoard!",
        authorId: 1,
        messageableId: 1,
        messageableType: "channel",
        createdAt: "2021-05-05T02:01:59.705Z"
      },
      2: {
        id: 2, 
        body: "Wow, this is so cool! It actually works!",
        authorId: 2,
        messageableId: 1,
        messageableType: "channel",
        createdAt: "2021-05-05T02:04:35.970Z"
      },
      3: {
        id: 3,
        body: "This is a test message",
        authorId: 3,
        messageableId: 3,
        messageableType: "channel",
        createdAt: "2021-05-05T02:06:20.238Z"
      },
      4: {
        id: 4,
        body: "The test was successful! Cool",
        authorId: 3,
        messageableId: 3,
        messageableType: "channel",
        createdAt: "2021-05-05T02:06:25.031Z"
      },
      5: {
        id: 5,
        body: "How do I make a pokemon server??",
        authorId: 7,
        messageableId: 1,
        messageableType: "channel",
        createdAt: "2021-05-05T02:12:12.076Z"
      },
      6: {
        id: 6,
        body: "Let's discuss why I'm the best avenger...",
        authorId: 9,
        messageableId: 4,
        messageableType: "channel",
        createdAt: "2021-05-05T02:13:56.841Z"
      },
      7: {
        id: 7,
        body: "You're not... it's Steve Rogers",
        authorId: 7,
        messageableId: 4,
        messageableType: "channel",
        createdAt: "2021-05-05T02:16:09.968Z"
      },
      8: {
        id: 8,
        body: "Steve doesn't even know how GuildBoard works.",
        authorId: 9,
        messageableId: 4,
        messageableType: "channel",
        createdAt: "2021-05-05T02:16:56.759Z"
      },
      9: {
        id: 9,
        body: "So hyped for Loki! The trailer looked sweet",
        authorId: 7,
        messageableId: 5,
        messageableType: "channel",
        createdAt: "2021-05-05T02:18:28.875Z"
      },
      10: {
        id: 10,
        body: "squirtle11, scroll to the bottom of the server sidebar and click on the 'add a server' button",
        authorId: 1,
        messageableId: 1,
        messageableType: "direct_message",
        createdAt: "2021-05-05T02:20:31.309Z"
      },
      11: {
        id: 11,
        body: "Tony, I'm smarter than you",
        authorId: 10,
        messageableId: 2,
        messageableType: "direct_message",
        createdAt: "2021-05-05T02:21:18.197Z"
      }
    },
    directMessages: {
      1: {
        id: 1
      },
      2: {
        id: 2
      }
    },
    memberships: {
      1: {
        id: 1,
        userId: 1,
        joinableId: 1,
        joinableType: "channel"
      },
      2: {
        id: 2,
        userId: 2,
        joinableId: 1,
        joinableType: "channel"
      },
      3: {
        id: 3,
        userId: 3,
        joinableId: 1,
        joinableType: "channel"
      },
      4: {
        id: 4,
        userId: 3,
        joinableId: 3,
        joinableType: "channel"
      },
      5: {
        id: 5,
        userId: 7,
        joinableId: 1,
        joinableType: "channel"
      },
      6: {
        id: 6,
        userId: 9,
        joinableId: 1,
        joinableType: "channel"
      },
      7: {
        id: 7,
        userId: 9,
        joinableId: 4,
        joinableType: "channel"
      },
      8: {
        id: 8,
        userId: 9,
        joinableId: 5,
        joinableType: "channel"
      },
      9: {
        id: 9,
        userId: 7,
        joinableId: 4,
        joinableType: "channel"
      },
      10: {
        id: 10,
        userId: 7,
        joinableId: 5,
        joinableType: "channel"
      },
      11: {
        id: 11,
        userId: 10,
        joinableId: 1,
        joinableType: "channel"
      },
      12: {
        id: 12,
        userId: 1,
        joinableId: 1,
        joinableType: "direct_message"
      },
      13: {
        id: 13,
        userId: 7,
        joinableId: 1,
        joinableType: "direct_message"
      },
      14: {
        id: 14,
        userId: 10,
        joinableId: 2,
        joinableType: "direct_message"
      },
      15: {
        id: 15,
        userId: 9,
        joinableId: 2,
        joinableType: "direct_message"
      }
    }
  },
  ui: {
    loading: true,
    modal: "logout"
  },
  session: {
    currentUserId: 1
  },
  errors: {
    signup: ['The email or username you have entered is taken', 'Password must be a minimum of 6 characters long'],
    login: ['Login or password is invalid. Please try again']
  }
}
```