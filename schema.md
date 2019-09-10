## Users

| column name      | data type     | details                   |
| -----------------|:-------------:| --------------------------:
| `id`             | integer       | not null, primary key     |
| `first_name`     | string        | not null                  |
| `last_name`      | string        | not null                  |
| `email`          | string        | not null, indexed, unique |
| `password_digest`| string        | not null                  |  
| `session_token`  | string        | not null, indexed, unique |   
| `created_at`     | datetime      | not null                  | 
| `updated_at`     | datetime      | not null                  |

- users has many bookings
- user has many spots
---

## Bookings

| column name      | data type     | details                         |
| -----------------|:-------------:| --------------------------------:
| `id`             | integer       | not null, primary key           |
| `guest_id`       | integer       | not null, indexed, foreign key  |
| `spot_id`        | integer       | not null, indexed, foreign key  |
| `num_guest`      | integer       | not null                        |
| `total_price`    | integer       | not null                        |
| `check_in`       | date          | not null                        |
| `check_out`      | date          | not null                        |
| `created_at`     | datetime      | not null                        | 
| `updated_at`     | datetime      | not null                        |

- bookings belongs to a guest
- bookings belong to a spot

---

## Spots

| column name      | data type     | details                   |
| -----------------|:-------------:| -------------------------:|
| `id`             | integer       | not null, primary key     |
| `host_id`        | integer       | not null, indexed, foreign key  |
| `title`          | string        | not null                  |
| `description`    | text          | not null                  |
| `price`          | integer       | not null                  |
| `lat`            | float         | not null                  |
| `lng`            | float         | not null                  |
| `group_size`     | integer       | not null                  |
| `filter`         | boolean       | not null                  |
| `amenities`      | boolean       | not null                  |
| `created_at`     | datetime      | not null                  | 
| `updated_at`     | datetime      | not null                  |

- spot has many bookings
- spot belongs to a host
---

## Reviews

| column name      | data type     | details                   |
| -----------------|:-------------:| -------------------------:|
| `id`             | integer       | not null, primary key     |
| `author_id`      | integer       | not null, indexed, foreign key  |
| `spot_id`        | integer       | not null, indexed, foreign key  |
| `title`          | string        | not null                  |
| `body`           | text          | not null                  |
| `created_at`     | datetime      | not null                  |
| `updated_at`     | datetime      | not null                  |

---


*will update filters later*
* filters - spot locations - boolean
* amenities - boolean - array?
* do i need an array of available spots?
* should i implement reviews?
* essentials?
* locations - array? do i need to track locations
* should we have one giant table?