# Database Schema

***

## `users`

| Column Name       | Data Type | Details                         |
|-------------------|-----------|---------------------------------|
| `id`              | integer   | not null, indexed, primary key  |
| `username`        | string    | not null, indexed, unique       |
| `email`           | string    | not null, indexed, unique       |
| `pic_url`         | string    | not null, unique                |
| `password_digest` | string    | not null                        |
| `session_token`   | string    | not null, indexed, unique       |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

• index on  `username, unique: true` <br/>
• index on  `email, unique: true` <br/>
• index on  `session_token, unique: true` <br/>

***

## `blogs`

| Column Name       | Data Type | Details                         |
|-------------------|-----------|---------------------------------|
| `id`              | integer   | not null, indexed, primary key  |
| `name`            | string    | not null, indexed, unique       |
| `title`           | string    | not null, indexed, unique       |
| `description`     | string    |                                 |
| `banner_pic_url`  | string    |                                 |
| `author_id`       | integer   | not null, foreign key           |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

• index on  `username, unique: true` <br/>
• index on  `email, unique: true` <br/>
• index on  `session_token, unique: true` <br/>

***

## `posts`

| Column Name       | Data Type | Details                         |
|-------------------|-----------|---------------------------------|
| `id`              | integer   | not null, indexed, primary key  |
| `title`           | string    | not null, indexed, unique       |
| `text`            | string    |                                 |
| `pic_url`         | string    |                                 |
| `author_id`       | integer   | not null, indexed, foreign key  |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

• index on  `username, unique: true` <br/>
• index on  `email, unique: true` <br/>
• index on  `session_token, unique: true` <br/>