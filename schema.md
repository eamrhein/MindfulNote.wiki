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
* index on `email, unique : true`
* index on `session_token unique: true`
## `notebooks`
| column name  	        |  data type 	|   details	                   |
|---	                |---	        |---	                           |
|   `id`                |  integer 	|   not null, primary key          |
|   `title`	        |   string	|   not null, indexed   	   |
|   `author_id` 	|   integer	|   not null, indexed, foreign key |
|   `created_at`	|   datetime	|   not null            	   |
|   `updated_at`	|   datetime	|   not null            	   |
* `author_id` references `users`
* index on `title`
* index on `author_id`
## `notes`
| column name  	        |  data type 	|   details	                   |
|---	                |---	        |---	                           |
|   `id`                |  integer 	|   not null, primary key          |
|   `title`	        |   string	|   not null, indexed          	   |
|   `body`      	|   text	|   not null             	   |
|   `author_id` 	|   integer	|   not null, indexed, foreign key |
|   `notebook_id` 	|   integer	|   foreign key          	   |
|   `created_at`	|   datetime	|   not null            	   |
|   `updated_at`	|   datetime	|   not null            	   |
* `author_id` references `users`
* `notebook_id` references `notebook`
* index on `title`
* index on `author_id`
## `notetags`
| column name  	        |  data type 	|   details	                        |
|---	                |---	        |---	                                |
|   `id`                |  integer 	|   not null, primary key               |
|   `tag_id`	        |   integer	|   not null, indexed, foreign key   	|
|   `note_id` 	        |   integer	|   not null, indexed,  foreign key	|
|   `created_at`	|   datetime	|   not null            	        |
|   `updated_at`	|   datetime	|   not null            	        |
* `note_id` references `notes`
* `tag_id` refrences `tags`
* index on `tag_id`
* index on `note_id`
## `tags`
| column name  	        |  data type 	|   details	                |
|---	                |---	        |---	                        |
|   `id`                |  integer 	|   not null, primary ke        |
|   `tag_name`	        |   string	|   not null, indexed,          |
|   `created_at`	|   datetime	|   not null            	|
|   `updated_at`	|   datetime	|   not null            	|
* index on `tag_name`


