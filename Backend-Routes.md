# Backend Routes

## HTML

+ `GET` / StaticPagesController#FrontendIndex

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed events and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `events`
+ `GET /api/events` - returns relevant events (filtered by `data`/`params`)
+ `GET /api/events/:id` - returns single event
+ `POST /api/events` - creates an event
+ `PATCH /api/events/:id` - edit an event
+ `DELETE /api/events/:id` - remove an event

### `tickets`
+ `GET /api/tickets` - returns all relevant tickets
+ `GET /api/tickets/:id` - returns a single ticket
+ `POST /api/tickets` - creates a ticket
+ `DELETE /api/tickets/:id` - deletes tickets

### `likes`
+ `POST /api/likes` - like an event
+ `DELETE /api/likes/:id` - unlike an event

### `follows`
+ `POST /api/follows` - follow an account (creator)
+ `DELETE /api/follows/:id` - unfollow an account

