# Frontend Routes

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/feed`
  * ` PhotoIndex`
    * `PhotoIndexItem`
  * `NavbarIndex`
    * `AccountIndex`
 


* `/photos/new`
  * `UploadForm`
  * `PhotoOptionIndex`
    * `PhotoOptionItem`

  * `NavbarIndex`
    * `AccountIndex`


* `/alubms/new`
  * `AlbumForm`
  * `AlbumOptionIndex`
    * `AlbumOptionItem`
  * `NavbarIndex`
    * `AccountIndex`

* `/photos/:photoId`
  * `PhotoIndex`
  * `CommentIndex`
    * `CommentIndexItem`
  * `StatsIndex`
    * `StatsIndexItem`
  * `NavbarIndex`
    * `AccountIndex`

* `/alubums/:albumId`
  * `AlbumIndex`
    * `PhotoIndex`
      * `PhotoIndexItem`

  * `NavbarIndex`
    * `AccountIndex`

