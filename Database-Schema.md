PostgresQL database schema.

## `DB Diagram`

![Image 2-13-22 at 3 40 PM](https://user-images.githubusercontent.com/81714737/153776781-afa89da6-3353-4743-a0e5-53c3d22f0dcc.jpg)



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
| profile_img_url| STRING(255)   | NOT NULL         |
| hashedPassword | STRING.BINARY | NOT NULL         |


## `Pins`





## `Boards`



## `Pins_Boards`



## `Follows`


