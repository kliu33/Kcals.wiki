backend routes

## users
- `GET` `/api/users` - Returns the user information 
- `POST` `/api/users` - Signing up

## session
- `GET` `/api/session` - Restoring session
- `POST` `/api/session` - Logging in
- `DELETE` `/api/session` - Logging out

## groups
- `GET` `/api/servers` - Returns group list
- `POST` `/api/servers/:id` - Creating group
- `DELETE` `/api/servers` - Deleting a group
- `PATCH` `/api/servers/:id` - Editing a group

## channels
- `POST` `/api/channels` - Creating a channel
- `DELETE` `/api/channels/:id` - Deleting a channel
- `PATCH` `/api/channels/:id` - Editing a channel

## messages
- `POST` `/api/messages` - Sending a message 
- `DELETE` `/api/messages/:id` - Deleting a message
- `PATCH` `/api/messages/:id` - Editing a message

## reactions
- `POST` `/api/reactions` - Applying a reaction
- `DELETE` `/api/reactions` - Removing a reaction
