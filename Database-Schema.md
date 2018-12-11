## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`email`           | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`fname`           | string    | not null
`lname`           | string	  | not null
`create_at`       | datetime	| not null
`updated_at`      | datetime  | not null
---
* index on `email, unique: true`


## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id`            | integer   | not null, primary key
`home_id`       | integer    | not null, indexed, foreign key
`rating`        | integer   | not null
`user_id`       | integer    | not null, indexed, foreign key
`body`          | string    | not null
`create_at`     | datetime	| not null
`updated_at`    | datetime  | not null
---
* `home_id` references `homes`
* `user_id` references `users`
* index on `home_id`
* index on `user_id`

## `bookings`
column name     | data type | details
----------------|-----------|-----------------------
`id`            | integer   | not null, primary key
`home_id`       | integer    | not null, indexed, foreign key
`num_guests`    | string    | not null
`user_id`       | integer    | not null, indexed, foreign key
`start`         | datetime  | not null
`end`           | datetime  | not null
`create_at`     | datetime  | not null
`updated_at`    | datetime  | not null
`total_cost`    | integewr  | not null
---
* `home_id` references `homes`
* `user_id` references `users`
* index on `home_id`
* index on `user_id`

## `homes`
column name     | data type | details
----------------|-----------|-----------------------
`id`            | integer   | not null, primary key
`owner_id`      | integer    | not null, indexed, foreign key
`num_guests`    | integer    | not null
`price`         | integer    | not null
`city`          | string    | not null, indexed
`state`         | string    | not null
`zip`           | integer   | not null
`country`       | string    | not null
`type`          | string    | not null
`bed_count`     | integer   | not null
`bathrooms`     | integer   | not null
`bedrooms`      | integer   | not null
`create_at`     | datetime  | not null
`updated_at`    | datetime  | not null
---
* `owner_id` references `users`
* index on `owner_id`
* index on `city`

## `photos`
column name     | data type | details
----------------|-----------|-----------------------
`id`            | integer   | not null, primary key
`home_id`       | integer    | not null, indexed, foreign key
---
* `home_id` references `homes`
* index on `home_id`