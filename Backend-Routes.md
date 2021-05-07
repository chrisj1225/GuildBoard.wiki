# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:current_user_id` current user show page- shows email, username and logout button
* `GET /api/servers/:server_id/users` returns all users that are joined to a specific server (server member sidebar)
* `GET /api/direct_messages/:dm_id/users` returns the 2 users in a direct message. 
* `POST /api/users` new user signup- returns new users information
* `PATCH /api/users/:user_id` edit current user information (update email, username)

Notes:

Need to filter list of server's users to show each user only once. Since memberships join users and channels, the association may retrieve duplicate instances of users. 

### `sessions`
* `POST /api/session` user login
* `DELETE /api/session` user logout

### `servers`
* `GET /api/servers` returns list of all servers 
* `GET /api/servers/:server_id` returns single server
* `GET /api/users/:user_id/servers` gets list of all servers current_user is joined to (server sidebar)
* `POST /api/servers` create a new server
* `PATCH /api/servers/:server_id` edit a server (update title, description)
* `DELETE /api/servers/:server_id` delete a server (current_user id must match owner_id)

Notes:

Need to filter list of current_user's servers to show each server only once. Since memberships join users and channels, the association may retrieve duplicate instances of servers. 

### `channels`
* `GET /api/servers/:server_id/channels` returns list of all channels 
* `GET /api/servers/:server_id/channels/:channel_id` returns single channels 
* `GET /api/users/:user_id/channels` gets list of all channels current_user is a member of
* `POST /api/servers/:server_id/channels`create a new channel
* `PATCH /api/servers/:server_id/channels/:channel_id` edit a channel (update title)
* `DELETE /api/servers/:server_id/channels/:channel_id` delete a channel

### `direct_messages`
* `GET /api/users/:user_id/direct_messages` returns all direct_messages instance current_user belongs to (DM sidebar)
* `GET /api/users/:user_id/direct_messages/:dm_id` returns single direct_message 
* `POST /api/direct_messages` create a new direct_message

### `messages`
* `GET /api/servers/:server_id/channels/:channel_id/messages` returns all messages in a channel
* `GET /api/direct_messages/:dm_id/messages` returns all messages in a direct_message
* `POST /api/servers/:server_id/channels/:channel_id/messages` post a new message in a channel
* `POST /api/direct_messages/:dm_id/messages` post a new message in a direct_message
* `PATCH /api/servers/:server_id/channels/:channel_id/messages/:message_id` edit a message in a channel
* `PATCH /api/direct_messages/:dm_id/messages/:message_id` edit a message in a direct_message
* `DELETE /api/servers/:server_id/channels/:channel_id/messages/:message_id` delete a message in a channel
* `DELETE /api/direct_messages/:dm_id/messages/:message_id` delete a message in a direct_message

### `memberships`
* `POST /api/servers/:server_id/channels/:channel_id/memberships` adds current user as a member of the current channel
* `POST /api/direct_messages/:dm_id/memberships` adds current user to direct_message
* `DELETE /api/servers/:server_id/channels/:channel_id/memberships/:membership_id` removes current user from current channel

Note:

Members cannot leave a direct_message. 