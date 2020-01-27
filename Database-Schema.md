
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

• index on  `id, unique: true` <br/>
• index on  `username, unique: true` <br/>
• index on  `email, unique: true` <br/>
• index on  `session_token, unique: true` <br/>

***

## `blogs`

| Column Name       | Data Type | Details                         |
|-------------------|-----------|---------------------------------|
| `id`              | integer   | not null, indexed, primary key  |
| `title`           | string    | not null                        |
| `description`     | string    |                                 |
| `banner_pic_url`  | string    |                                 |
| `author_id`       | integer   | not null, indexed, foreign key  |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

• index on  `id, unique: true` <br/>
• index on  `name, unique: true` <br/>
• index on  `author_id` <br/>

***

## `posts`

| Column Name       | Data Type | Details                         |
|-------------------|-----------|---------------------------------|
| `id`              | integer   | not null, indexed, primary key  |
| `title`           | string    | not null, indexed               |
| `text`            | string    |                                 |
| `pic_url`         | string    |                                 |
| `blog_id`         | integer   | not null, indexed, foreign key  |
| `cname_path`      | string    | (might be used for DNS reroute?)|
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

• index on  `id, unique: true` <br/>
• index on  `title` <br/>
• index on  `author_id` <br/>

***

## `more tables?`

Tables that could / should maybe be added for more features.

• `likes table` joining `user_id` with `post_id` <br/>
• `follows table` joining `user_id` with `blog_id` <br/>

**NOTE:** Could implement these but would rather attempt a CNAME / DNS reroute feature for blog pages if I have time after users/blogs/posts? Not sure how feasible it is.

***