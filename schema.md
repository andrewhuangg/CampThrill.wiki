## Users

| column name    | data type     | details                   |
| ---------------|:-------------:| --------------------------:
| id             | integer       | not null, primary key     |
| spot_id        | integer       | not null, unique          |
| first_name     | string        | not null                  |
| last_name      | string        | not null                  |
| email          | string        | not null, indexed, unique |
| password_digest| string        | not null                  |  
| session_token  | string        | not null, indexed, unique |   
| created_at     | datetime      | not null                  | 
| updated_at     | datetime      | not null                  |


## Bookings

| column name    | data type     | details                   |
| ---------------|:-------------:| --------------------------:
| id             | integer       | not null, primary key     |
| guest_id       | integer       | not null, indexed, foreign key  |
| spot_id        | integer       | not null, indexed, foreign key  |
| num_guest      | integer       | not null                  |
| total_price    | integer       | not null                  |
| check_in       | date          | not null                  |
| check_out      | date          | not null                  |
| created_at     | datetime      | not null                  | 
| updated_at     | datetime      | not null                  |


## Spots

| column name    | data type     | details                   |
| ---------------|:-------------:| --------------------------:
| id             | integer       | not null, primary key     |
| host_id        | integer       | not null, indexed, foreign key  |
| title          | string        | not null                  |
| description    | string        | not null                  |
| price          | integer       | not null                  |
| group_size     | integer       | not null                  |
| filter         | boolean       | not null                  |
| amenaties      | boolean       | not null                  |
| picture_url    | string        | not null                  |
| created_at     | datetime      | not null                  | 
| updated_at     | datetime      | not null                  |

*will update filters later*
* filters - spot locations
* amenaties - boolean - array?
* do i need an array of available spots?
* should i implement reviews?
* essentials?
* locations - array? do i need to track locations

*--------------------------------------*
should we have one giant table?
*--------------------------------------*

* users has many spots
* users are also a guest
* a guest belongs to a booking

* a spot belongs to a host
* a guest can book one spot
