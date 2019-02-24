##  Frontend Routes
* `Root`
  * `App`
     * `NavBar`
     * Main component of the application goes here
     *  `Footer`

The following routes will be defined in `App` and rendered between `NavBar` and `Footer`.
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `UserShow`
* `/photos`
  * `PhotoIndex`
* `/photos/new`
  * `PhotoForm`
* `/photos/:photoId`
  * `PhotoShow`
* `/photos/:photoId/edit`
  * `PhotoForm`
* `/albums`
  * `AlbumIndex`
* `/albums/:albumId`
  * `AlbumShow`
* `/albums/new`
  * `AlbumForm`
* `/albums/:albumId/edit`
  * `AlbumForm`