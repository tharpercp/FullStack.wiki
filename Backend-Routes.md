## HTML
***

* `GET /` - `StaticPagesController#root`

## API Endpoints
***

**`users`**

* `POST /api/users` - sign up

**`session`**

* `POST /api/session` - log in and return user object
* `DELETE /api/session` - log out

**`photos`**

* `GET /api/photos` - returns all photos and users who posted them
* `GET /api/photos/:id` - returns a specific photo with comments, and users who posted the comments
* `POST /api/photos/` - upload a photo with options to add tags or a comment

**`albums`**

* `GET /api/albums` - returns all albums
* `GET /api/albums/:id` - returns the album and all of the photos associated with it 
* `POST /api/albums/` - create album

**`comments`**

* `GET /api/photos/:photo_id/comments/` - returns all comments belonging to a photo. 
* `POST /api/comments` - create a comment
* `DELETE /api/comments/:id` - delete a comment








