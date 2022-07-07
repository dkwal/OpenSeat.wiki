## Organization for Frontend Components

* Root
  * App
    * `NavHeader`
      * `NavLinks`
        * `SignUp`
        * `SignIn`
        * `Search`
    * [Main Component]
    * `Footer`


***
The routes below will render the `[Main Component]` for each page. The `NavHeader` and `Footer` will render on every page. `SignUp` and `SignIn` should be replaced with icons for the user profile, upcoming reservations, and updates when the user is signed in.
***

## Routes
* `/`
  * `SearchBar`
  * `RestaurantsIndex`
* `/search`
  * `RestaurantsIndex`
  * `RestaurantsFilter`
* `/users/:userId`
  * `UserInfo`
  * `Reservations`
  * `Favorites`
* `/restaurants/:restaurantId`
  * `RestaurantDetails`
  * `RestaurantReviewIndex`
* `/reservations/new`
  * `CreateReservationForm`
* `/reservations/:reservationId`
  * `EditReservationForm`
* `/reviews/new`
  * `CreateReviewForm`
* `/reviews/:reviewId`
  * `EditReviewForm`