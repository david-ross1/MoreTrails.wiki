 ### __HTML__
+ `GET /` `StaticPagesController#root`
### __API Endpoints__
### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out
### `users`
+ `GET /api/users/:id` - returns user information 
+ `POST /api/users` - sign up
+ `PATCH /api/user/:id` - edit user information
### `trails`
+ `GET /api/trails` - returns relevant trails (filtered by `data/params`)
+ `GET /api/trails/:id` - returns trail 
### `parks`
+ `GET /api/parks` - returns parks
+ `GET /api/parks/:id` - returns park
### `reviews`
+ `GET /api/users/:userId/reviews` - returns relevant reviews (filtered by `data/params`)
+ `POST /api/reviews` - create review
+ `PATCH /api/reviews/:id` - edit review
+ `DELETE /api/reviews/:id` - delete review
### `photos`
+ `GET /api/photos` - returns relevant photos (filtered by `data/params`)
+ `POST /api/photos` - create photo
+ `DELETE /api/photos/:id` - delete photo
