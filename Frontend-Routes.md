**# Frontend Routes**

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`:

* `/`
  * `show posts PostIndex`
  * `make post PostForm`
  * `like`
  * `comment CommentForm`

* `/user/:user_id/post/:id`
  * `show post PostShow`
  * `like`
  * `comment CommentForm`

* `/user/:id`
  * `delete friend`
  * `make post PostForm`
  * `like`
  * `make friend`
  * `show user(friend) info`
  * `see all user's(friend's) posts`