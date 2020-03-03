# **Frontend Routes**

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * `ModalComponent`
    * (main component goes here)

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