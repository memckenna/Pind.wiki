PostgresQL database schema.

## `DB Diagram`


![EFE5EF4A-8555-400C-988B-17E41DECBFEF](https://user-images.githubusercontent.com/81714737/153962186-0b5df91f-ef88-4702-85d3-a531b40c229c.jpeg)



## `Users`
| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| username       | STRING(50)    | NOT NULL, UNIQUE |
| email          | STRING(255)   | NOT NULL, UNIQUE |
| first_name     | STRING(50)    | NOT NULL         |
| last_name      | STRING(50)    | NOT NULL         |
| bio            | TEXT          | NOT NULL         |
| age            | INTEGER       | NOT NULL         |
| profile_img_url| TEXT          | NOT NULL         |
| hashedPassword | STRING.BINARY | NOT NULL         |


## `Pins`

| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| title          | STRING(255)   | NOT NULL         |
| description    | TEXT          | NOT NULL         |
| source_link    | TEXT          | NOT NULL         |
| photo_url      | TEXT          | NOT NULL         |
| user_id        | INTEGER       | NOT NULL, FK     |

* `user_id` references `users` table

## `Boards`

| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| title          | STRING(255)   | NOT NULL         |
| description    | TEXT          | NOT NULL         |
| public         | BOOLEAN       | NOT NULL         |
| user_id        | INTEGER       | NOT NULL, FK     |

* `user_id` references `users` table


## `Pins_Boards`

| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| pin_id         | INTEGER       | NOT NULL, FK     |
| board_id       | INTEGER       | NOT NULL, FK     |

* `pin_id` references `pins` table
* `board_id` references `boards` table


## `User Follows`

| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| follower_id    | INTEGER       | NOT NULL, FK     |
| followed_id    | INTEGER       | NOT NULL, FK     |

* `follower_id` references the id of `users` table that is doing the following
* `followed_id` references the id of the `users` table that is being followed


# BONUS

## `Comments`

| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| content        | TEXT          | NOT NULL         |
| pin_id         | INTEGER       | NOT NULL, FK     |
| user_id        | INTEGER       | NOT NULL, FK     |

* `pin_id` references `pins` table
* `user_id` references `users` table


## `Board Follows`

| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| user_id        | INTEGER       | NOT NULL, FK     |
| board_id       | INTEGER       | NOT NULL, FK     |

* `board_id` references `boards` table
* `user_id` references `users` table