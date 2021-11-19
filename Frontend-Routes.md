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
  * `NavbarIndex`
    * `AccountIndex`

* `/photos/:photoId`
  * `PhotoIndex`
  * `CommentIndex`
  * `StatsIndex`
  * `NavbarIndex`
    * `AccountIndex`

* `/alubums/:albumId`
  * `Album`
    * `PhotoIndex`
      * `PhotoIndexItem`
  * `NavbarIndex`
    * `AccountIndex`

