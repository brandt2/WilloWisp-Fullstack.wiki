## `Users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `fname`           | string        | not null                  |
| `lname`           | string        | not null                  |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

+ index on `username`, unique: true
+ index on `email`, unique: true
+ index on `session_token`, unique: true

## `Photos`

| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null, indexed              |
| `description`     | string        |                                |
| `owner_id`        | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

+ `owner_id` references `users`
+ index on `title`
+ index on `owner_id`


## `Albums`

| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null                       |
| `description`     | string        |                                |
| `owner_id`        | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

+ `owner_id` references `users`
+ index on `owner_id`

## `Photo-Albums`

| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `photo_id`        | string        | not null, indexed, foreign key |
| `owner_id`        | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

+ `owner_id` references `users`
+ `photo_id` references `photos`
+ index on `owner_id` and `photo_id`

## `Comments`

| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `owner_id`        | integer       | not null, indexed, foreign key |
| `photo_id`        | string        | not null, indexed, foreign key |
| `body`            | string        | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

+ `owner_id` references `users`
+ `photo_id` references `photos`
+ index on `owner_id` and `photo_id`

## `Tags`

| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `tag_name`        | integer       | not null                       |
| `photo_id`        | string        | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

+ `photo_id` references `photos`
+ index on `photo_id`