# HTML
* `GET /StaticPagesController#root`
# API Endpoints
## `users`
* `GET /api/users/:id`
    * `returns the profile of the user with the specified id`
* `POST /api/users`
    * `sign up`
## `session`
* `POST `/api/session`
    * `login`
* `DELETE /api/session`
    * `logout`
## `servers`
* `GET /api/servers`
    * `returns all servers of which the user is a member`
* `GET /api/servers/:id`
    * `returns the server with the specified id`
* `POST /api/servers`
    * `create new server`
* `PATCH /api/servers/:id`
    * `update existing server with the specified id`
* `DELETE /api/servers`
    * `delete the server with the specified id`
## `channels`
* `GET /api/servers/:server_id/channels`
    * `returns all channels of the specified server`
* `GET /api/servers/:server_id/channels/:id`
    * `returns the channel with the specified id`
* `POST /api/servers/:server_id/channels`
    * `create new channel`
* `PATCH /api/servers/:server_id/channels/:id`
    * `update existing channel with the specified id`
* `DELETE /api/servers/:server_id/channels/:id`
    * `delete the channel with the specified id`
## `channelMessages`
* `GET /api/channels/:channel_id/messages`
    * `returns all messages of the specified channel`
* `POST /api/channels/:channel_id/messages`
    * `create new message`
* `PATCH /api/channels/:channel_id/messages/:id`
    * `update existing message with the specified id`
* `DELETE /api/channels/:channel_id/messages/:id`
    * `delete the message with the specified id`
## `privateMessages`
* `GET /api/users/:user_id/private_messages`
    * `returns all private messages of the specified user`
* `POST /api/users/:user_id/private_messages`
    * `create new private message`
* `PATCH /api/users/:user_id/private_messages/:id`
    * `update existing private message with the specified id`
* `DELETE /api/users/:user_id/private_messages/:id`
    * `delete the private message with the specified id`