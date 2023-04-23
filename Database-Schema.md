### `users`
| __column name__ | __data type__ |        __details__        |
|-----------------|---------------|---------------------------|
|`id`             |     bigint    | not null, primary key     |
|`name`           |     string    | not null, indexed         |
|`lastname`       |     string    | not null, indexed         |
|`email`          |     string    | not null, indexed, unique |
|`password_digest`|     string    | not null                  |
|`session_token`  |     string    | not null, indexed, unique |
|`created_at`     |    datetime   | not null                  |
|`update_at`      |    datetime   | not null                  |

- index on `name`
- index on `lastname`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many post`
- `has_many likes`
- `has_many comments`


### `posts`
| __column name__ | __data type__ |          __details__           |
|-----------------|---------------|--------------------------------|
|      `id`       |     bigint    | not null, primary key          |
|    `content`    |     string    | not null                       |
|   `author_id`   |     bigint    | not null, indexed, foreign key |
|   `created_at`  |    datatime   | not null                       |
|   `updated_at`  |    datatime   | not null                       |

- `author_id` references `users`
- index on `author_id`
- `belongs_to user`


### `comments`
| __column name__ | __data type__ |          __details__           |
|-----------------|---------------|--------------------------------|
|      `id`       |     bigint    | not null, primary key          |
|    `content`    |     string    | not null                       |
|   `author_id`   |     integer   | not null, indexed, foreign key |
|    `post_id`    |     integer   | not null, indexed, foreign key |
|   `created_at`  |    datatime   | not null                       |
|   `updated_at`  |    datatime   | not null                       |

- `author_id` references `users`
- `post_id` references `posts`
- index on `author_id, unique: true`
- index on `post_id, unique: true`
- `belongs_to post`
- `belongs_to user`


### `likes`
| __column name__ | __data type__ |          __details__           |
|-----------------|---------------|--------------------------------|
|      `id`       |     bigint    | not null, primary key          |
|    `post_id`    |     integer   | not null, indexed, foreign key |
|   `author_id`   |     integer   | not null, indexed, foreign key |
|   `created_at`  |    datatime   | not null                       |
|   `updated_at`  |    datatime   | not null                       |

- `post_id` references `posts`
- `author_id` references `users`
- index on `[:author_id, :post_id], unique: true`
- `belongs_to user`
- `belongs_to post`