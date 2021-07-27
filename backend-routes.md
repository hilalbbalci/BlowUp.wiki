# HTML
* `GET / StaticPagesController#root`

# API Endpoints

 ### `users`

* `GET /api/users` - returns the users matching the search text
* `GET /api/users/:id` - returns the user information
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

# photos
* `GET /api/photos` - returns relevant photos
* `GET /api/photos/:id` - returns a photo
* `POST /api/photos` - post a new photo
* `PATCH /api/photos/:id` - edit the photo
* `DELETE /api/photos/:id` - remove a photo

# likes
* `POST /api/likes` - like a photo
* `DELETE /api/likes/:id` - unlike a photo

# comments
* `POST /api/comments` - comment on a photo
* `DELETE /api/comments/:id` - delete the comment

# follows
* `POST /api/follows` - follow a user
* `DELETE /api/follows/:id` - unfollow a user