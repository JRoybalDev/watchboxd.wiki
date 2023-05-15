# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

* `/films`
    * `GET /films` view all films
    * `GET /films/{film_id}` view film by id
    * `POST /films` add a new film to site
    * `PUT /films/{film_id}` update a film's details
    * `DELETE /films/{film_id}` delete a film by id

* `/lists`
    * `GET /lists` view all lists
    * `GET /lists/{list_id}` view list by id
    * `POST /lists` create a new list
    * `PUT /lists/{list_id}` update a list by id
    * `DELETE /lists/{list_id}` delete a list by id

* `/likes`
    * `GET /likes` view all of the current user's likes
    * `GET /likes/{like_id}` view the current user's like by id
    * `POST /likes/{film_id}` create a like for the film the current user selected
    * `DELETE /likes/{film_id}` delete a like for the film the current user selected

* `/users`
    * `GET /users` view all the users
    * `GET /users/watchlist` view the current user's watchlist
    * `GET /users/{user_id}` view a specific user by id
    * `POST /users` create a new user
    * `PUT /users` update the current user
    * `DELETE /users` delete the current user
