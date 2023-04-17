
### Listings 

| Column     | Data Type | Details                        |
|------------|-----------|--------------------------------|
| `id`         | integer   | primary key, not null, indexed |
| `address`    | string    | not null                       |
| `city`       | string    | not null                       |
| `state`      | string    | not null                       |
| `zip_code`   | string    | not null                       |
| `position`   | array    | not null                       |
| `price`      | decimal   | not null                       |
| `poster_id`  | integer   | not null, unique, foreign_key  |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

### Favorites 

| Column     | Data Type | Details                              |
|------------|-----------|--------------------------------------|
| `id`         | integer   | primary key, not null                |
| `user_id`    | integer   | not null, foreign key to users.id    |
| `listing_id` | integer   | not null, foreign key to listings.id |
| `created_at` | datetime  | not null                             |
| `updated_at` | datetime  | not null                             |



### Users 

| Column          | Data Type | Details               |
|-----------------|-----------|-----------------------|
| `id`              | integer   | primary key, not null |
| `email`           | string    | not null, unique      |
| `password_digest` | string    | not null              |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |







