# **Database Diagram**

![Database Diagram](https://i.imgur.com/BiPbVOS.png)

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

## `film_details`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| studio_name | string    | not null                  |
| country     | string    | not null                  |
| language    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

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

## `films_watched`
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