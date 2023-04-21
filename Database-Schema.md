
### `listings` 

| Column     | Data Type | Details                        |
|------------|-----------|--------------------------------|
| `id`         | integer   | primary key, not null, indexed |
| `address`    | string    | not null                       |
| `city`       | string    | not null                       |
| `state`      | string    | not null                       |
| `zip_code`   | string    | not null                       |
| `price`      | decimal   | not null                       |
| `poster_id`  | integer   | not null, unique, foreign_key  |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on poster_id, unique: true
* poster_id foreign key referencing user table primary key

### `favorites` 

| Column     | Data Type | Details                              |
|------------|-----------|--------------------------------------|
| `id`         | integer   | primary key, not null                |
| `user_id`    | integer   | not null, foreign key to users.id    |
| `listing_id` | integer   | not null, foreign key to listings.id |
| `created_at` | datetime  | not null                             |
| `updated_at` | datetime  | not null                             |

* index on user_id, listing_id
* user_id foreign key referencing user table primary key
* listing_id foreign key referencing listing table primary key


### `users` 

| Column          | Data Type | Details               |
|-----------------|-----------|-----------------------|
| `id`              | integer   | primary key, not null |
| `email`           | string    | not null, unique      |
| `username`           | string    | not null, unique      |
| `password_digest` | string    | not null              |
| `session_token` | string    | not null              |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

* index on email, id, username, unique: true
* index on session_token, unique: true








