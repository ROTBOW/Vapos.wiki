## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns a user's information
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out


### `games`
* `GET /api/games` - returns title and price on all games
* `GET /api/games/:id` - returns all info on a specific game

### `cart`
* `GET /api/users/:id/cart` - returns a user's cart items
* `POST /api/users/:id/cart` - add game to user's cart

### `library`
* `GET /api/users/:id/library` - returns a user's library items
* `POST /api/users/:id/library` - add game to user's library