# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

* `/api/films`
    * `GET /api/films` view all films
    * `GET /api/films/{film_id}` view film by id
    * `POST /api/films` add a new film to site
    * `PUT /api/films/{film_id}` update a film's details
    * `DELETE /api/films/{film_id}` delete a film by id

* `/api/lists`
    * `GET /api/lists` view all lists
    * `GET /api/lists/{list_id}` view list by id
    * `POST /api/lists` create a new list
    * `PUT /api/lists/{list_id}` update a list by id
    * `DELETE /api/lists/{list_id}` delete a list by id

* `/api/likes`
    * `GET /api/likes` view all of the current user's likes
    * `GET /api/likes/{like_id}` view the current user's like by id
    * `POST /api/likes/{film_id}` create a like for the film the current user selected
    * `DELETE /api/likes/{film_id}` delete a like for the film the current user selected

* `/api/users`
    * `GET /api/users` view all the users
    * `GET /api/users/watchlist` view the current user's watchlist
    * `GET /api/users/{user_id}` view a specific user by id
    * `POST /api/users` create a new user
    * `PUT /api/users` update the current user
    * `DELETE /api/users` delete the current user
