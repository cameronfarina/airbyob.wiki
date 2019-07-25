# Users

| column name | data type | details               | indexed|
|-------------|-----------|-----------------------|--------|
| id          | integer   | not null, primary key | false  |
| name        | string    | not null              | fale   |
| email       | string    | not null              | true   |

index: email


# Listings

| column name  | data type | details                                  |
|--------------|-----------|------------------------------------------|
| id           | integer   | not null, primary key                    |
| host_id      | integer   | not null, foreign_key (references hosts) |
| location     | string    | not null                                 |
| description  | string    | not null                                 |
| is_furnished | boolean   | not null                                 |
| price        | float     | not null                                 |



# Photos

| column name | data type | details                                     |
|-------------|-----------|---------------------------------------------|
| id          | integer   | not null, primary key                       |
| user_id     | integer   | not null, foreign key (references users)    |
| listing_id  | integer   | not null, foreign key (references listings) |
| url         | string    | not null                                    |
| caption     | string    | not null                                    |


# BookingSlots

| column name | data type | details                                     |
|-------------|-----------|---------------------------------------------|
| id          | integer   | not null, primary key                       |
| user_id     | integer   | not null, foreign key (references users)    |
| listing_id  | integer   | not null, foreign key (references listings) |
| start_date  | date      | not null                                    |
| end_date    | date      | not null                                    |


# Hosts

| column name | data type | details                                  |
|-------------|-----------|------------------------------------------|
| id          | integer   | not null, primary key                    |
| user_id     | integer   | not null, foreign key (references users) |
| name        | string    | not null                                 |
| email       | string    | not null                                 |



# Reviews

| column name     | data type | details                                          |
|-----------------|-----------|--------------------------------------------------|
| id              | integer   | not null, primary key                            |
| user_id         | integer   | not null, foreign key (references users)         |
| host_id         | integer   | not null, foreign key (references hosts)         |
| listing_id      | integer   | not null, foreign key (references listings)      |
| booking_slot_id | integer   | not null, foreign key (references booking_slots) |
| body            | text      | not null                                         |
| stars           | integer   | not null                                         |


