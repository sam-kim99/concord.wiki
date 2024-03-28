```
{
  "entities": {
    "users": {
      "1": {
        "id": 1,
        "username": "user1",
        "email": "user1@example.com",
      },
      "2": {
        "id": 2,
        "username": "user2",
        "email": "user2@example.com",
      }
    },
    "servers": {
      "1": {
        "id": 1,
        "name": "Sample Server",
        "owner_id": 1,
      }
    },
    "memberships": {
      "1": {
        "id": 1,
        "user_id": 1,
        "server_id": 1,
        "admin": true,
      },
      "2": {
        "id": 2,
        "user_id": 2,
        "server_id": 1,
        "admin": false,
      }
    },
    "channels": {
      "1": {
        "id": 1,
        "name": "general",
        "server_id": 1,
      },
      "2": {
        "id": 2,
        "name": "conversation",
        "owner_id": 1,
       }
    },
    "messages": {
    "1": {
      "id": 1,
      "user_id": 1,
      "channel_id": 1,
      "content": "happy to be here!"
      }
    },
    "friendships": {
    "1": {
      "id": 1,
      "user_id": 1,
      "friend_id": 2,
      "status": "approved"
      }
    }
  },
  "ui": {
    "modal": false
  },
  "errors": {},
  "session": {
    "currentUserId": 1
  }
}
```