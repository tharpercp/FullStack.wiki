# Backend Routes

## HTML
***

* `GET /` - `StaticPagesController#root`

# API Endpoints
***

**`users`**

* `POST /api/users` - sign up

**`session`**

* `POST /api/session` - log in
* `DELETE /api/session` - log out

**`photos`**

* `GET /api/photos` - returns all photos
* `GET /api/photos/:id` - returns a specific photo
* `POST /api/photos/` - create photo
* `PATCH /api/photos/:id` - edit a photo
* `DELETE /api/photos/:id` - remove a photo

**`albums`**

* `GET /api/albums` - returns all albums
* `GET /api/albums/:id` - returns a specific album
* `POST /api/albums/` - create album
* `PATCH /api/albums/:id` - edit an album
* `DELETE /api/albums/:id` - remove an album

**`comments`**

* `POST /api/comments` - create a comment
* `DELETE /api/comments/:id` - delete a comment








