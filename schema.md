### Users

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



### Photos

***
| column name | data type | details           |
|-------------|-----------|-------------------|
| `id`        | integer   | primary key       |
| `img_link`  | string    | not null          |
| `author_id` | integer   | not null, indexed |
| `body`      | string    | not null          |
| `created_at`| datetime  | not null          |
| `updated_at`| datetime  | not null          |

* `author_id` references `users`
* index on `author_id`
* `belongs_to user`
* `has_many comments`

### Albums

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


### Comments

***

| column name 	| data type 	| details           	|
|-------------	|-----------	|-------------------	|
| `id`          | integer   	| primary key       	|
| `body`        | string    	| not null          	|
| `commenter_id`| integer   	| not null, indexed 	|
| `post_id`     | integer   	| not null, indexed 	|
| `created_at`  | datetime  	| not null          	|
| `updated_at`  | datetime  	| not null          	|

* a user post may have many comments
* all comments belong to one `post_id`
* index on `commenter_id` and `post_id`
* `belongs_to photo`

### Tags

***

| column name 	| data type 	| details           	|
|-------------	|-----------	|-------------------	|
| `id`          | integer   	| primary key       	|
| `tag_name`    | string    	| not null          	|
| `user_id`     | integer   	| not null, indexed 	|
| `post_id`     | integer   	| not null, indexed 	|
| `created_at`  | datetime  	| not null          	|
| `updated_at`  | datetime  	| not null          	|

* index on `user_id`
* index on `post_id`

