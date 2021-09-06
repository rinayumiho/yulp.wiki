# Backend Routes

## HTML 

* `GET / StaticPagesController#root`

## API Endpoints

### `Businesses`

* `GET /api/businesses` - returns the index of the businesses based on the search

* `GET /api/businesses/:id` - gets the business with the specific id


### `users`

* `GET /api/users` - returns the user information of displayed reviews and for the User Search feature

* `PATCH /api/users/:id` - edit user's informatioin

* `POST /api/users` - sign up

* `DELETE /api/users/:id` - permanently delete the user

### `session`

* `POST /api/session` - sign in

* `DELETE /api/session` - sign out

### `reviews`

* `GET /api/reviews` - return relevant reviews (filtered by `data`/`params`)

* `GET /api/reviews/:id` - return a review

* `POST /api/reviews` - create a review

* `PATCH /api/reviews/:id` - edit a review

* `DELETE /api/reviews/:id` - remove a review

### `tags` (usefuls/funnys/cools, 3 routes seperately but share the same format)

* `POST /api/tags`- tag the review useful/funny/cool

* `DELETE /api/tags/:id` - revoke the tag useful/funny/cool for the review

