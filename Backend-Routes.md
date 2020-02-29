# **Backend Routes**

# HTML

* `GET / StaticPagesController#root`

# API Endpoints

## `users`

* `POST /api/users` - create a user
* `DELETE /api/users/:id` - delete a user
* `PATCH /api/users/:id` - edit a user

## `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `posts`

* `POST /api/posts` - create a post
* `DELETE /api/posts/:id` - delete a certain post
* `PATCH /api/posts/:id` - edit a post
* `GET /api/posts/` - custom index route for post

## `likes`

* `POST /api/likes` - create a like
* `DELETE /api/likes/:id` - delete a certain like

## `userInfo`

* `POST /api/userInfo` - create info
* `DELETE /api/userInfo/:id` - delete info
* `PATCH /api/userInfo/:id` - edit info

## `comments`

* `POST /api/comments` - create a comment
* `DELETE /api/comments/:id` - delete a comment
* `PATCH /api/comments/:id` - edit a comment

## `friends`

* `POST /api/friends` - create a friend (add friend)
* `DELETE /api/friends/:id` - delete a friend (unfriend)