{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Shawn Spencer",
        img_url: "https://onlinepicstorage.com/pineapple.jpg"
      },
      2: {
        id: 2,
        username: "Burton Guster",
        img_url: "https://onlinepicstorage.com/blueberry.jpg"
      }
    },
    servers: {
      1: {
        id: 1,
        name: "Fake Psych Characters",
        owner_id: 1
      }
    },
    serverMembers: {
      1: {
        id: 1
        server_id: 1,
        member_id: 1
      },
      2: {
        id: 2
        server_id: 1,
        member_id: 2
      },
    },
    channels: {
      1: {
        id: 1,
        name: "psychic detective gigs",
        server_id: 1
      },
      2: {
        id: 2,
        name: "messing with lassie",
        server_id: 1
      }
    }.
    channelMessages: {
      1: {
        id: 1,
        body: "Gus, we got a case! I think it might be Despereaux!",
        author_id: 1,
        channel_id: 1
      },
      2: {
        id: 1,
        body: "I've been slowly increasing the weight of lassies phone using small weights, Im gonna take them out today and see what 
               happens",
        author_id: 1,
        channel_id: 2
      },
    },
    privateMessages: {
      1: {
        id: 1,
        body: "Hey Gus, I was thinking for todays case I'd call you Burtholemew Gusterfield",
        sender_id: 1,
        receiver_id: 2
      },
      2: {
        id: 2,
        body: "No Shawn, you have to use my real name",
        sender_id: 2,
        receiver_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["incorrect username/password combination"],
    messages: ["message cannot be blank"],
    servers: ["server name cannot be blank"]
  },
  session: { currentUserId: 1 }
}