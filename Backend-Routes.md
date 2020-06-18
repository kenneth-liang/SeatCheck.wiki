## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` 
* `POST /api/users` -signs up a user 

### `session`
* `POST /api/session` -logs in user 
* `DELETE /api/session` - logs out user

### restaurants 
* `GET /api/restaurants` - shows all restaurants (index)
* `GET /api/restaurants/:id` - returns a restaurant

### ratings 
* `GET /api/restaurants/:restaurant_id/ratings` - shows all ratings/reviews for a restaurant 
* `POST /api/restaurants/:restaurant_id/ratings` - creates a rating/review for a restaurant
* `DELETE /api/restaurants/:restaurant_id/ratings/:id` - deletes a rating/review for a restaurant

### reservations 
* `GET /api/restaurants/:restaurant_id/reservation` - shows reservation for a restaurant the user made
* `POST /api/restaurants/:restaurant_id/reservation` - creates a reservation for a restaurant
* `DELETE /api/restaurants/:restaurant_id/reservation/:id` - cancels a reservation for a restaurant 

### favorites
* `POST /api/restaurants/:restaurant_id/favorite` - favorites/bookmarks a restaurant 
* `DELETE /api/restaurants/:restaurant_id/favorite` - removes favorites/bookmarks to a restaurant

 
