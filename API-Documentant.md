API routes used by the frontend for accessing the database

## `Splash`
* `GET /api/`
   * renders the landing page where users can sign up, log in, or log in as a Demo user

## `Sessions`
* `GET /api/auth`
   * return information of logged in user
* `POST /api/auth/signup` 
   * sign up/create a new user
* `POST /api/auth/login`
   * login an existing user
* `DELETE /api/auth` 
   * logout a user


## `Users`
* `GET /api/users/`
   * will get all users
* `GET /api/users/:id` 
   * displays a specified user's profile information
* `PATCH /api/users:id`
   * edit a specified user's profile
* `DELETE /api/users/:id`
   * delete a specified user's profile


## `Boards`
* `GET /api/boards`
   * displays all users boards
* `GET /api/boards/:id`
   * display a single board
*  `PATCH /api/boards/:id`
   * edit a single board
*  `POST /api/boards`
   * create a new board
*  `DELETE /api/boards/:id`
   * delete a single board


## `Pins`
* `GET /api/pins`
   * displays all users pins
* `GET /api/pins/:id`
   * display a single pin
*  `PATCH /api/pins/:id`
   * edit a single pin
*  `POST /api/pins`
   * create a new pin
*  `DELETE /api/pins/:id`
   * delete a single pin


## `Follows`
* `GET /api/users/follow`
   * get all user followers/followed
* `POST /api/users/:id/follow`
   * follow a user
* `DELETE /api/users/:id/follow`
   * unfollow a user