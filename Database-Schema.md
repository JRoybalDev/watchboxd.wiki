# **Database Diagram**

![Database Diagram](https://i.imgur.com/rkL9ehq.png)

# **Database Tables**

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| first_name  | string    | not null                  |
| last_name   | string    | not null                  |
| username    | string    | not null                  |
| email       | string    | not null                  |
| password    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

### Users Routes
* `GET /api/users` view all the users
* `GET /api/users/watchlist` view the current user's watchlist
* `GET /api/users/{user_id}` view a specific user by id
* `POST /api/users` create a new user
* `PUT /api/users` update the current user
* `DELETE /api/users` delete the current user

## `films`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| title       | string    | not null                  |
| year        | integer   | not null                  |
| description | string    | not null                  |
| background_img_url | string | not null |
| trailer_url | string    | not null                  |
| tile_img_url   | string    | not null                  |
| director    | string    | not null                  |
| genre       | string    | not null                  |
| details_id  | integer   | not null, foreign key     |
| user_id     | integer   | not null, foreign key     |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* `details_id` references `film_details.id` table
* `user_id` references `users.id` table

### Films Routes
* `GET /api/films` view all films
* `POST /api/films` add a new film to site
* `PUT /api/films/{film_id}` update a film's details
* `DELETE /api/films/{film_id}` delete a film by id

## `film_details`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| studio_name | string    | not null                  |
| country     | string    | not null                  |
| language    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

### Film Details Routes
* `GET /api/films/{film_id}` view film by id

## `lists`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| list_name   | string    | not null                  |
| is_private  | boolean   | not null, default=True    |
| user_id     | string    | not null, foreign key     |
| film_id     | string    | not null, foreign key     |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* `user_id` references `users.id` table
* `film_id` references `films.id` table

### Lists Routes
* `GET /api/lists` view all lists
* `GET /api/lists/{list_id}` view list by id
* `POST /api/lists` create a new list
* `PUT /api/lists/{list_id}` update a list by id
* `DELETE /api/lists/{list_id}` delete a list by id

## `film_lists`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| film_id     | integer   | not null, foreign key     |
| list_id     | integer   | not null, foreign key     |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* `film_id` references `films.id` table
* `list_id` references `lists.id` table

## `want_to_watches`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| film_id     | integer   | not null, foreign key     |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* `user_id` references `users.id` table
* `film_id` references `films.id` table

## `likes`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| film_id     | integer   | not null, foreign key     |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* `user_id` references `users.id` table
* `film_id` references `films.id` table

### Likes Routes
* `GET /api/likes` view all of the current user's likes
* `GET /api/likes/{like_id}` view the current user's like by id
* `POST /api/likes/{film_id}` create a like for the film the current user selected
* `DELETE /api/likes/{film_id}` delete a like for the film the current user selected