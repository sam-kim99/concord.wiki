```
{
  "entities": {
    "users": {
      "1": {
        "id": 1,
        "username": "user1",
        "email": "user1@example.com",
        "password_digest": "hashed_password_here",
        "created_at": "2024-03-24T12:00:00Z",
        "updated_at": "2024-03-24T12:00:00Z"
      },
      "2": {
        "id": 2,
        "username": "user2",
        "email": "user2@example.com",
        "password_digest": "hashed_password_here",
        "created_at": "2024-03-24T12:00:00Z",
        "updated_at": "2024-03-24T12:00:00Z"
      }
    },
    "servers": {
      "1": {
        "id": 1,
        "name": "Sample Server",
        "owner_id": 1,
        "created_at": "2024-03-24T12:00:00Z",
        "updated_at": "2024-03-24T12:00:00Z"
      }
    },
    "memberships": {
      "1": {
        "id": 1,
        "user_id": 1,
        "server_id": 1,
        "admin": true,
        "created_at": "2024-03-24T12:00:00Z",
        "updated_at": "2024-03-24T12:00:00Z"
      },
      "2": {
        "id": 2,
        "user_id": 2,
        "server_id": 1,
        "admin": false,
        "created_at": "2024-03-24T12:00:00Z",
        "updated_at": "2024-03-24T12:00:00Z"
      }
    },
    "channels": {
      "1": {
        "id": 1,
        "name": "general",
        "server_id": 1,
        "created_at": "2024-03-24T12:00:00Z",
        "updated_at": "2024-03-24T12:00:00Z"
      }
    },
    "messages": {},
    "directmessages": {},
    "friendships": {}
  },
  "ui": {
    "loading": false,
    "modal": false
  },
  "errors": {},
  "session": {
    "currentUserId": 1
  }
}
```