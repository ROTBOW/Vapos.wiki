* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)

The following routes, defined in App, will render components after NavBar.

* `/`
  * `GameIndex`
    * `Carousel`
    * `GamesGrid`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/game/search`
  * `GameList`
    * `GameItem`

* `/game/:id`
  * `Gallery`
  * `GameDetails`

* `user/cart`
  * `GameList`
    * `GameItem`

* `user/library`
  * `GameList`
    * `GameItem`

* `user/wishlist`
  * `GameList`
    * `GameItem`