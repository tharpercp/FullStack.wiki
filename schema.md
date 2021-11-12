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