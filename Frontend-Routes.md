# Frontend Routes

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/feed`
  * ` PhotoIndex`
    * `PhotoIndexItem`
  * `NavForm`
    * `AccountForm`


* `/photos/new`
  * `UploadForm`
  * `PhotoOptionIndex`
    * `PhotoOptionItem`


* `/alubms/new`
  * `AlbumForm`
  * `AlbumOptionIndex`
    * `AlbumOptionItem`

* `/photos/:photoId`
  * `Photo`
  * `CommentIndex`
    * `CommentIndexItem`
  * `StatsIndex`
    * `CommentCount`
    * `ViewCount`

* `/alubums/:albumId`
  * `AlbumShow`
  * `PhotoIndex`
    * `PhotoIndexItem`

