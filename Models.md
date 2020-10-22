# Users
| name      | Type     | Misc     |
| --------- |:--------:| --------:|
| id        | int      | NOT NULL |
| name      | char(50) | NOT NULL |
| city      | char(20) | NOT NULL |
| state     | char(20) | NOT NULL |
| password  | char(100)| NOT NULL |
# Reservations
| name          | Type     | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| user_id       | int      | NOT NULL, FK |
| restaurant_id | int      | NOT NULL, FK |
| group_of      | int      | NOT NULL     |
| start_datetime| date     | NOT NULL     |

# Reviews

| name          | Type     | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| user_id       | int      | NOT NULL, FK |
| restaurant_id | int      | NOT NULL, FK |
| content       | text     | NOT NULL     |
| rating        | int      | NOT NULL     |
# Favorites
| name          | Type     | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| user_id       | int      | NOT NULL, FK |
| restaurant_id | int      | NOT NULL, FK |
# Restaraunts

| name          | Type     | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| name          | char(50) | NOT NULL     |
| address       | char(200)| NOT NULL     |
| city          | char(20) | NOT NULL     |
| state         | char(20) | NOT NULL     |
| avg_rating    | float(1) | NOT NULL     |
| min_price     | int      | NOT NULL     |
| max_price     | int      | NOT NULL     |