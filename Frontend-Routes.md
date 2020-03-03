# **Frontend Routes**

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`:

* `/`
  * `Splash`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignupForm`
* `/wall/:id`
  * `PostIndex`
    * `PostIndexItem`
  * `PostForm`
  * `CommentForm`
* `/users/:id`
  * `ProfileComponent`
  * `ProfileForm`
* `/users/:id/friends`
  * `FriendsComponent`