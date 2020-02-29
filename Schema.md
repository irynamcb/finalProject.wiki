# Database Schema

## `users`

|   column name   	| data type 	|          details          	|
|---------------	|---------	|-------------------------	|
| `id`             	| integer   	| not null, primary key     	|
| `first_name`      	| string    	| not null                  	|
| `last_name`       	| string    	| not null                  	|
| `email`           	| string    	| not null, indexed, unique 	|
| `password_digest` 	| string    	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `user_info`

| column name 	| data type 	|             details            	|
|-----------	|---------	|------------------------------	        |
| `id`         	| integer   	| not null, primary key          	|
| `user_id`    	| integer   	| not null, indexed, foreign key 	|
| `gender`      | string    	| not null                       	|
| `birthday`   	| datetime  	| not null                       	|
| `about`      	| string    	|                                	|
| `education`  	| string    	|                                	|
| `location`  	| string    	|                                	|

## `posts`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `author_id`  	| integer   	| not null, indexed, foreign key 	|
| `body`       	| text      	| not null                       	|
| `created_at`  | datetime  	| not null                       	|
| `parent_id`  	| integer  	| not null, indexed, foreign key        |

* parent_id is the user_id of the wall the post is on

## `comments`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`         	| integer   	| not null, primary key          	|
| `author_id`  	| integer   	| not null, indexed, foreign key 	|
| `body`       	| text      	| not null                       	|
| `created_at` 	| datetime  	| not null                       	|
| `post_id`    	| integer   	| not null, indexed, foreign key 	|

## `likes`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `author_id`  	| integer   	| not null, indexed, foreign key 	|
| `post_id`    	| integer   	| indexed, foreign key           	|
| `comment_id` 	| integer   	| indexed, foreign key           	|
| `created_at` 	| datetime  	| not null                       	|

## `friends`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`         	| integer   	| not null, primary key          	|
| `user_id`    	| integer   	| not null, indexed, foreign key 	|
| `friend_id`  	| integer   	| not null, indexed, foreign key 	|
| `status`     	| string    	| not null                       	|

* status is either friend or request