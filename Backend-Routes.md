# Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
## `users`
* `POST /api/users` - sign up
## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## `portfolio`
* `GET /api/portfolio/:id` - gets portfolio information
* `POST /api/portfolio` - create new investment portfolio
* `PATCH /api/portfolio/:id` - edit portfolio information add / remove pies
* `DELETE /api/portfolio/:id` - delete portfolio
## `pie`
* `GET /api/pie/:id` - gets pie information
* `POST /api/pie` - create new pie
* `PATCH /api/pie/:id` - edit pie add / remove stocks
* `DELETE /api/pie/:id` - delete pie
## `stock`
* `GET /api/stock` - gets all stocks
* `GET /api/stock/:id` - gets single stock's information
## `holdings`
* `POST /api/holdings` - allows user to buy stocks
* `PATCH /api/holdings/:id` - allows user to buy / sell stocks they hold
* `DELETE /api/holdings/:id` - allows user to sell stocks