# TheTrails Database Schema

## ``users``
| Column Name     | Data Type | Details                              |
|-----------------|-----------|--------------------------------------|
| `id`              | bigint    | not null, primary key                |
| `username`        | string    | not null, indexed, unique            |
| `email`           | string    | not null, indexed, unique            |
| `password_digest` | string    | not null                             |
| `session_token`   | string    | not null, indexed, unique            |
| `created_at`      | datetime  | not null                             |
| `updated_at`      | datetime  | not null                             |

### Indexes:
- Index on `username`, unique: true
- Index on `email`, unique: true
- Index on `session_token`, unique: true

### Associations:
- `has_many :reviews`

## ``trails``
| Column Name | Data Type | Details                          |
|-------------|-----------|----------------------------------|
| `id`          | bigint    | not null, primary key            |
| `name`        | string    | not null                         |
| `location`    | string    | not null                         |
| `length`      | float     | not null                         |
| `difficulty`  | string    |                                  |
| `description` | text      |                                  |
| `created_at`  | datetime  | not null                         |
| `updated_at`  | datetime  | not null                         |

## `reviews`
| Column Name | Data Type | Details                          |
|-------------|-----------|----------------------------------|
| `id`          | bigint    | not null, primary key            |
| `user_id`     | bigint    | not null, indexed, foreign key  |
| `trail_id`   | bigint    | not null, indexed, foreign key  |
| `rating`      | integer   | not null                         |
| comment     | text      |                                  |
| `created_at`  | datetime  | not null                         |
| `updated_at`  | datetime  | not null                         |

### Foreign Keys:
- `user_id` references `users`
- `trail_id` references `trails`

### Associations:
- `belongs_to :user`
- `belongs_to :trail`

## ``ratings``
| Column Name | Data Type | Details                          |
|-------------|-----------|----------------------------------|
| `id`          | bigint    | not null, primary key            |
| `user_id`     | bigint    | not null, indexed, foreign key  |
| `trail_id`    | bigint    | not null, indexed, foreign key  |
| `rating`      | integer   | not null                         |
| `created_at`  | datetime  | not null                         |
| `updated_at`  | datetime  | not null                         |

### Foreign Keys:
- `user_id` references `users`
- `trail_id` references `trails`

### Associations:
- `belongs_to :user`
- `belongs_to :trail`

