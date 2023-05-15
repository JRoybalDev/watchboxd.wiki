# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

* `/films`
    * `GET /films` view all films
    * `GET /films/{film_id}` view film by specific id
    * `POST /films` add a new film to site
    * `PUT /films/{film_id}` update a film's details
    * `DELETE /films/{film_id}` delete a film by a specific id

* `/lists`
    * `GET /films/{film_id}` view film by specific id

* `/users`
