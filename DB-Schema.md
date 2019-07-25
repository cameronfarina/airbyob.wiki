# Users

| column name | data type | details               | indexed|
|-------------|-----------|-----------------------|--------|
| id          | integer   | not null, primary key | true   |
| name        | string    | not null              | false  |
| email       | string    | not null              | true   |
| created_at  | datetime  | not null              | false  |
| updated_at  | datetime  | not null              | false  |


# Listings

| column name  | data type | details                                  |indexed |
|--------------|-----------|------------------------------------------|--------|
| id           | integer   | not null, primary key                    | true   |
| host_id      | integer   | not null, foreign_key (references hosts) | true   |
| city         | string    | not null                                 | true   |
| state        | string    | not null                                 | true   |
| country      | string    | not null                                 | true   |
| address      | string    | not null                                 | true   |
| description  | string    | not null                                 | false  |
| is_furnished | boolean   | not null                                 | false  |
| price        | float     | not null                                 | false  |
| created_at   | datetime  | not null                                 | false  |
| updated_at   | datetime  | not null                                 | false  |



# Photos

| column name | data type | details                                     |indexed |
|-------------|-----------|---------------------------------------------|--------|
| id          | integer   | not null, primary key                       | true   |
| user_id     | integer   | not null, foreign key (references users)    | true   |
| listing_id  | integer   | not null, foreign key (references listings) | true   |
| url         | string    | not null                                    | false  |
| caption     | string    | not null                                    | false  |
| created_at  | datetime  | not null                                    | false  |
| updated_at  | datetime  | not null                                    | false  |


# BookingSlots

| column name | data type | details                                     |indexed |
|-------------|-----------|---------------------------------------------|--------|
| id          | integer   | not null, primary key                       | true   |
| user_id     | integer   | not null, foreign key (references users)    | true   |
| listing_id  | integer   | not null, foreign key (references listings) | true   |
| start_date  | date      | not null                                    | false  |
| end_date    | date      | not null                                    | false  |
| created_at  | datetime  | not null                                    | false  |
| updated_at  | datetime  | not null                                    | false  |

# Hosts

| column name | data type | details                                  |indexed |
|-------------|-----------|------------------------------------------|--------|
| id          | integer   | not null, primary key                    | true   |
| user_id     | integer   | not null, foreign key (references users) | true   |
| name        | string    | not null                                 | false  |
| email       | string    | not null                                 | true   |
| created_at  | datetime  | not null                                 | false  |
| updated_at  | datetime  | not null                                 | false  |


# Reviews

| column name     | data type | details                                          |indexed |
|-----------------|-----------|--------------------------------------------------|--------|
| id              | integer   | not null, primary key                            | false  |
| user_id         | integer   | not null, foreign key (references users)         | false  |
| host_id         | integer   | not null, foreign key (references hosts)         | false  |
| listing_id      | integer   | not null, foreign key (references listings)      | false  |
| booking_slot_id | integer   | not null, foreign key (references booking_slots) | false  |
| body            | text      | not null                                         | false  |
| stars           | integer   | not null                                         | false  |
| created_at      | datetime  | not null                                         | false  |
| updated_at      | datetime  | not null                                         | false  |

