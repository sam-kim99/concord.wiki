# Backend Routes

## HTML
- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### Users
- `GET /api/users/:id` - Get user by ID
- `POST /api/users/:id` - Create new user

### Servers
- `GET /api/servers` - Get all servers
- `POST `/api/servers` - Create a new server
- `GET /api/servers/:id` - Get server details by ID
- `DELETE /api/servers/:id` - Deletes a server

### Channels
- `GET /api/channels/:channel_id` - Get a specific channel
- `POST /api/channels` - Create a new channel in a server
- `PATCH /api/channels/:channel_id` - Update a channel
- `DELETE /api/channels/:channel_id` - Delete a channel

### Direct Messages
- `GET /api/direct-messages/:user_id` - Get direct messages with a specific user
- `POST /api/direct-messages/:user_id` - Send direct message to a user

### Friendships
- `POST /api/friendships` - Create a new friendship
- `DELETE /api/friendships/:id` - Remove friendship