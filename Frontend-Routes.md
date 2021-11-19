# Frontend Routes

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/feed`
  * ` PhotoIndex`
    * `PhotoIndexItem`
  * `NavbarIndex`
    * `NavbarIndexItem`
    * `AccountIndex`
      * `AccountIndexItem`


* `/photos/new`
  * `UploadForm`
  * `PhotoOptionIndex`
    * `PhotoOptionItem`


* `/alubms/new`
  * `AlbumForm`
  * `AlbumOptionIndex`
    * `AlbumOptionItem`

* `/photos/:photoId`
  * `PhotoIndex`
  * `CommentIndex`
    * `CommentIndexItem`
  * `StatsIndex`
    * `StatsIndexItem`

* `/alubums/:albumId`
  * `AlbumIndex`
    * `PhotoIndex`
      * `PhotoIndexItem`

