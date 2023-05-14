# **Database Diagram**

![Database Diagram](https://i.imgur.com/Q1ZD6wN.png)

# **Database Tables**

## `profiles`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| first_name  | string    | not null                  |
| last_name   | string    | not null                  |
| email       | string    | not null                  |
| password    | string    | not null                  |
| account_type| boolean   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* `profiles.id` references `user_lists.user_id` table
* `profiles.id` references `user_watchlist.user_id` table
* `profiles.id` references `user_likes.user_id` table
* `profiles.id` references `films.member_id` table
