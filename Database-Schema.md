
### Listings 

| Column      | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | PRIMARY KEY, NOT NULL |
| `address`     | string    | NOT NULL              |
| `city`        | string    | NOT NULL              |
| `state`       | string    | NOT NULL              |
| `zip_code`    | string    | NOT NULL              |
| `price`       | decimal   | NOT NULL              |
| `description` | text      |                       |
| `created_at`  | datetime  | NOT NULL              |
| `updated_at`  | datetime  | NOT NULL              |

### Favorites 

|   Column   | Data Type |       Details      |
|:----------:|:---------:|:----------------------:|
| `id`         | integer   | PRIMARY KEY, NOT NULL  |
| `user_id`    | integer   | NOT NULL, FOREIGN KEY  |
| `listing_id` | integer   | NOT NULL, FOREIGN KEY  |
| `created_at` | datetime  | NOT NULL               |
| `updated_at` | datetime  | NOT NULL               |


### Users 

| Column          | Data Type | Details           |
|-----------------|-----------|-----------------------|
| `id`              | integer   | PRIMARY KEY, NOT NULL |
| `email`           | string    | NOT NULL, UNIQUE      |
| `password_digest` | string    | NOT NULL              |
| `created_at`      | datetime  | NOT NULL              |
| `updated_at`      | datetime  | NOT NULL              |






