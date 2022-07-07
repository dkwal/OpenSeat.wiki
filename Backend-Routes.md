## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - User show page. Return information about user's reservations, reviews, and favorited restaurants
* `POST /api/users/` - Sign up a new user

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `restaurants`
* `GET /api/restaurants` - Restaurant index page that lists available restaurants.
* `GET /api/restaurants/:id` - Restaurant show page. Return information about restaurant such as rating, price range, type of food.

### `reservations`
* `GET /api/reservations/:id` - Display an individual reservation
* `POST /api/reservations/` - Create a new reservation
* `PATCH /api/reservations/:id` - Edit an existing reservation
* `DELETE /api/reservations/:id` - Delete an existing reservation

### `reviews`
* `GET` - Not needed as reviews should be included in show pages of users and restaurants
* `POST /api/reviews` - Create a review
* `PATCH /api/reviews/:id` - Edit an existing review
* `DELETE /api/reviews/:id` - Delete an existing review

### `favorites`
* `POST /api/favorites` - Create a new favorited restaurant
* `DELETE /api/favorites/:id` - Delete a previously favorited restaurant