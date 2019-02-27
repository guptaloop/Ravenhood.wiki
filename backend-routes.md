# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns user info for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `stocks`
* `GET /api/stocks` - return multiple stocks (companies)
* `GET /api/stocks/:id` - return 1 stock (company)

### `trades`
* `GET /api/trades` - returns all trades made by current user
* `GET /api/trades/:id` - returns 1 trade made by current user
* `POST /api/trades` - adds a trade for current user
* `PATCH /api/trades/:id` - edits a trade
* `DELETE /api/trades/:id` - removes a trade

### `watchedStocks`
* `GET /api/watchedStocks` - returns all stocks current user's watchlist
* `POST /api/watchedStocks` - adds stock to current user's watchlist
* `DELETE /api/watchedStocks/:id` - removes stock from current user's watchlist

### `news`
* `GET /api/news` - returns all relevant news