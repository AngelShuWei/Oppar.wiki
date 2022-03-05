## Users
Unregistered users can signup for an account with the signup link
* `POST /signup`

Registered users can log in
* `POST /login`

Logged in users can logout
* `POST /logout`

## Photos
Users can view photos
* `GET /api/photos`
* `GET /api/photos/:photoId`

Users can create photos
* `POST /api/photos`

Users can edit photos
* `PATCH /api/photos/:photoId`

Users can delete photos
* `DELETE /api/photos/:photoId`

## Albums
Users can view albums
* `GET /api/albums`
* `GET /api/albums/:albumId`

Users can create albums
* `POST /api/albums`

Users can edit albums
* `PATCH /api/albums/:albumId`

Users can delete albums
* `DELETE /api/albums/:albumId`

## Comments
Users can view comments
* `GET /api/photos/:photoId`

Users can create, view, edit, and delete comments
* `POST /api/photos/:photoId`

Users can edit comments
* `PATCH /api/photos/:photoId`

Users can delete comments
* `DELETE /api/photos/:photoId`

## Favorites
Users can view favorites
* `GET /api/favorites/`

Users can create favorites
* `POST /api/photos/:photoId`

Users can delete favorites
* `DELETE /api/photos/:photoId`
