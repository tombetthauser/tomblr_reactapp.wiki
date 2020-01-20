# Database Schema

***

## users

***

| Column Name       | Data Type | details                     |
|-------------------|-----------|-----------------------------|
| `id`              | integer   | not null, primary key       |
| `username`        | string    | not null, indexed, unique   |
| `email`           | string    | not null, indexed, unique   |           |
| `password_digest` | string    | not null                    |
| `session_token`   | string    | not null, indexed, unique   |
| `created_at`      | datetime  | not null                    |
| `updated_at`      | datetime  | not null                    |

• index on  `username, unique: true` <br/>
• index on  `email, unique: true` <br/>
• index on  `session_token, unique: true` <br/>
