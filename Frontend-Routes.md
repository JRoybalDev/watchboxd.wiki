# User-facing routes

## `/`
### Landing page/Home page
This page displays the landing page where users can login/signup. When logged in, the content of the page will change. (Login and signup will use modals.)
* `GET /`

## `/films`
This page displays all the films.
* `GET /films` view all the films
* `GET /films/{film_id}` view a single film

## `/lists`
This page displays all the lists across all the users. (Creating and deleting a list will use modals.)
* `GET /lists` view all the lists
* `GET /lists/{list_id}` view a single list
* `POST /lists` create a list
* `PUT /lists/{list_id}` edit a list
* `DELETE /lists/{list_id)` delete a list

## `/members`
This page displays all the users on the site.
* `GET /members` view all the users
* `GET /members/{member_id}` view a specific user

## `/profile`
This pages displays the current user's profile where most of their public information can be found.
* `GET /profile` view the current user's profile
* `GET /profile/lists` view the current user's lists

## `/watchlist`
This page displays a watchlist that belongs to the current user. Similar to a list but it is created automatically when an account is created. (A watchlist cannot be deleted. Only modified.)
* `GET /watchlist` view the current user's watchlist
* `PUT /watchlist` update the current user's watchlist

## `/likes`
This page displays the current user's likes.
* `GET /likes`

## `/dashboard`
This page displays a dashboard for the Current User.
* `GET /dashboard` view the dashboard of the current user
* `GET /dashboard/films` view all the current user's added films
* `POST /dashboard/film` button on the dashboard to add a film to the site
* `PUT /dashboard/film/{film_id}` button on a film tile to edit an existing film
* `DELETE /dashboard/film/{film_id}` button to delete an existing film
