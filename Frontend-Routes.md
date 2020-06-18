Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
  * `ReserverationComponent`
  * `RestaurantSearchComponent`
* `/signup`
  * `sessionform`
* `/login`
  * `sessionform`
* `/restaurants`
  * `RestaurantsIndex`
    * `RestaurantsIndexItem`
  * `RestaurantsIndex`
* `/restaurants/:restaurant_id`
  * `RestaurantComponent`
  * `ReserverationComponent`
  * `RatingsIndex`
    * `RatingIndexItem`
    * `AddRatingForm`
* `/users/:user_id`
  * `UserProfileComponent`
  * `UserReservationsComponent`
  * `UserRatingsComponent`
  * `UserFavoritesComponent`





