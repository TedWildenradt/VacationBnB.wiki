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
`image_url`       | string    | default
---


## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id`            | integer   | not null, primary key
`home_id`       | string    | not null, indexed
`rating`        | integer   | not null
`user_id`       | string    | not null, indexed
`body`          | string    | not null
`create_at`     | datetime	| not null
`updated_at`    | datetime  | not null
---

## `bookings`
column name     | data type | details
----------------|-----------|-----------------------
`id`            | integer   | not null, primary key
`home_id`       | string    | not null, indexed
`num_guests`    | string    | not null
`user_id`       | string    | not null, indexed
`start`         | string    | not null
`end`           | string	  | not null
`create_at`     | datetime	| not null
`updated_at`    | datetime  | not null
`total_cost`    | datetime  | not null
---

## `homes`
column name     | data type | details
----------------|-----------|-----------------------
`id`            | integer   | not null, primary key
`owner_id`      | string    | not null, indexed
`num_guests`    | string    | not null
`price`         | string    | not null
`city`          | string    | not null, indexed
`state`         | string    | not null
`zip`           | datetime  | not null
`country`       | datetime  | not null
`type`          | datetime  | not null
`bed_count`     | datetime  | not null
`bathrooms`     | datetime  | not null
`bedrooms`      | datetime  | not null
`create_at`     | datetime  | not null
`updated_at`    | datetime  | not null
---
