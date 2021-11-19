### `users`

***
| column name      | data type | details                         |
|----------------- |-----------|---------------------------------|
| `id`             | integer   | primary key                     |
| `username`       | string    | not null, unique true, indexed  |
| `password_digest`| string    | not null                        |
| `session_token`  | string    | not null, unique true, indexed  |
| `created at`     | datetime  | not null                        |
| `updated at`     | datetime  | not null                        |

* index on `username, unique: true`
* index on `session_token, unique: true`
* `has_many albums`
* `has_many photos`



### `photos`

***
| column name | data type | details           |
|-------------|-----------|-------------------|
| `id`        | integer   | primary key       |
| `img_link`  | string    | not null          |
| `user_id`   | integer   | not null, indexed |
| `body`      | string    | not null          |
| `album_id`  | integer   | indexed           |
| `created_at`| datetime  | not null          |
| `updated_at`| datetime  | not null          |

* index on `user_id`
* `belongs_to user`
* `has_many comments`
* `has_many tags through photo_tags`

### `albums`

***
| column name 	| data type 	| details           	|
|-------------	|-----------	|-------------------	|
| `id`          | integer   	| primary key       	|
| `user_id`     | integer   	| not null, indexed 	|
| `body`        | string        | not null
| `created_at`  | datetime  	| not null          	|
| `updated_at`  | datetime  	| not null          	|

* each album will belong to a `user_id`
* index on `user_id`
* `belongs_to user`


### `comments`

***

| column name 	| data type 	| details           	|
|-------------	|-----------	|-------------------	|
| `id`          | integer   	| primary key       	|
| `body`        | string    	| not null          	|
| `user_id`| integer   	| not null, indexed 	|
| `photo_id`    | integer   	| not null, indexed 	|
| `created_at`  | datetime  	| not null          	|
| `updated_at`  | datetime  	| not null          	|

* index on `user_id` and `photo_id`
* `belongs_to photo`
* `belongs_to user`

### `tags`

***

| column name 	| data type 	| details           	|
|-------------	|-----------	|-------------------	|
| `id`          | integer   	| primary key       	|
| `name`        | string    	| not null          	|
| `user_id`     | integer   	| not null, indexed 	|
| `created_at`  | datetime  	| not null          	|
| `updated_at`  | datetime  	| not null          	|

* index on `user_id`
* `belongs_to user`
* `has_many photos through photo_tags`

### `photo_tags`

***

| column name 	| data type 	| details           	|
|-------------	|-----------	|-------------------	|
| `id `         | integer       | primary key           |
| `tag_id`      | integer   	| not null              |
| `photo_id`    | integer    	| not null          	|
| `created_at`  | datetime  	| not null          	|
| `updated_at`  | datetime  	| not null          	|

* `belongs_to tag`
* `belongs_to photo`

