# Backend Routes

## HTML 

* `GET / StaticPagesController#root`

## API Endpoints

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

* `POST /api/users/user_id/reviews` - create a review

* `PATCH /api/users/user_id/reviews/:id` - edit a review

* `DELETE /api/users/user_id/reviews/:id` - remove a review

### `tags` (usefuls/funnys/cools)

* `POST /api/users/user_id/tags`- tag the review useful/funny/cool

* `DELETE /api/users/user_id/tags/:id` - revoke the tag useful/funny/cool for the review

