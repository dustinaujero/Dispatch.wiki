# HTML
* `GET /` - StaticPagesController#root 
  * Render root

# API  
## users
* `GET /api/users/:id` - API::UsersController#show
  * Gets user info
* `POST /api/users` - API::UsersController#create
  * Create new User
* `PATCH /api/users/:id` - API::UsersController#update
  * Update current user 

*returns :id, :username, :img_url, :alias*

## session
* `POST /api/session` - API::SessionsController#create
  * Log in
* `DELETE /api/session` - API::SessionsController#destroy
  * Log out

## servers
* `GET /api/servers` - API::ServersController#index
  * Returns Servers of current user
* `POST /api/servers` - API::ServersController#create
  * Creates Server for current user
* `PATCH /api/servers/:id` - API::ServersController#update
  * Edit Server of current user
* `DELETE /api/servers/:id` - API::ServersController#destroy
  * Delete Server of current user

*returns :id, :moderators, :img_url, :channels*

## channels
* `GET /api/servers/:server_id/channels` - API::ChannelsController#index
  * Returns channels for a server
* `POST /api/servers/:server_id/channels` - API::ChannelsController#create
  * Creates a channel for server
* `PATCH /api/channels/:id` - API::ChannelsController#update
  * Edit channel
* `DELETE /api/channels/:id` - API::ChannelsController#destroy
  * Delete channel

*returns :id, :channel_name, :img_url, :users, :messages*

## messages
* `GET /api/channels/:channel_id/messages` - API::MessagesController#index
  * Gets all messages in a channel
* `POST /api/channels/:channel_id/messages` - API::MessagesController#create
  * Creates message in a channel
* `PATCH /api/messages/:id` - API::MessagesController#update
  * Edit message
* `DELETE /api/messages/:id` - API::MessagesController#destroy
  * Delete message

*returns :id, :user_id, :body, :created_at, :updated_at*
