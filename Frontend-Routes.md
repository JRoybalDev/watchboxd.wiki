# User-facing routes

## `/`
### Landing page/Home page
This page displays the landing page where users can login/signup. When logged in, the content of the page will change.
* `GET /`

## `/films`
This page displays all the films.
* `GET /films` 

## `/lists`
This page displays all the lists across all the users and members.
* `GET /lists`

## `/members`
This page displays all the users and members on the site.
* `GET /members`

## `/profile`
This pages displays the current user's profile where most of their public information can be found.
* `GET /profile`

## `/watchlist`
This page displays a watchlist that belongs to the current user. Similar to a list but it is created automatically when an account is created.
* `GET /watchlist`

## `/likes`
This page displays the current user's likes.
* `GET /likes`

## `/dashboard`
This page displays a dashboard ONLY if the user's account type is a Member.
* `GET /dashboard` view the dashboard of the current user
* `POST /dashboard/film` a button on the dashboard to add a film to the site
* `PUT /dashboard/film/{film_id} a button on a film tile to edit an existing film 
* `DELETE /dashboard/film/{film_id} a button to delete an existing film