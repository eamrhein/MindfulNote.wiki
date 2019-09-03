# Database Schema
## `users`
| column name  	        |  data type 	|   details	                |
|---	                |---	        |---	                        |
|   `id`                |  integer 	|   not null, primary key       |
|   `email`	        |   string	|   not null, indexed, unique	|
|   `password_digest`	|   string	|   not null             	|
|   `session_token`	|   string	|   not null , indexed, unique 	|
|   `created_at`	|   datetime	|   not null            	|
|   `updated_at`	|   datetime	|   not null            	|

## `notes`
| column name  	        |  data type 	|   details	                |
|---	                |---	        |---	                        |
|   `id`                |  integer 	|   not null, primary key       |
|   `title`	        |   string	|   not null, indexed   	|
|   `body`      	|   text	|   not null             	|
|   `author_id` 	|   integer	|   not null, indexed   	|
|   `notebook_id` 	|   integer	|   not null, indexed   	|
|   `created_at`	|   datetime	|   not null            	|
|   `updated_at`	|   datetime	|   not null            	|

## `notebook`
| column name  	        |  data type 	|   details	                |
|---	                |---	        |---	                        |
|   `id`                |  integer 	|   not null, primary key       |
|   `title`	        |   string	|   not null, indexed   	|
|   `author_id` 	|   integer	|   not null, indexed   	|
|   `created_at`	|   datetime	|   not null            	|
|   `updated_at`	|   datetime	|   not null            	|


