### Users

***
| column name     | data type | details                         |
|-----------------|-----------|---------------------------------|
| id              | integer   | primary key                     |
| username/email  | string    | not null, unique true, indexed  |
| password digest | string    | not null                        |
| session token   | string    | not null, unique true, indexed  |
| created at      | datetime  | not null                        |
| updated at      | datetime  | not null                        |

*index on `username, unique: true`
*index on `session_token, unique: true`


### Photos

***
| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | primary key       |
| img_link    | string    | not null          |
| author_id   | integer   | not null, indexed |
| body        | string    | not null          |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |

*`author_id` references `users`
* index on `author_id`

### Albums

***
| column name 	| data type 	| details           	|
|-------------	|-----------	|-------------------	|
| id          	| integer   	| primary key       	|
|      	        | integer   	| not null, indexed 	|
| user_id     	| integer   	| not null, indexed 	|
| created_at  	| datetime  	| not null          	|
| updated_at  	| datetime  	| not null          	|


### Comments

***

| column name 	| data type 	| details           	|
|-------------	|-----------	|-------------------	|
| id          	| integer   	| primary key       	|
| body        	| string    	| not null          	|
| commenter_id  | integer   	| not null, indexed 	|
| post_id     	| integer   	| not null, indexed 	|
| created_at  	| datetime  	| not null          	|
| updated_at  	| datetime  	| not null          	|


### Tags

***

| column name 	| data type 	| details           	|
|-------------	|-----------	|-------------------	|
| id          	| integer   	| primary key       	|
| body        	| string    	| not null          	|
| user_id     	| integer   	| not null, indexed 	|
| post_id     	| integer   	| not null, indexed 	|
| created_at  	| datetime  	| not null          	|
| updated_at  	| datetime  	| not null          	|
