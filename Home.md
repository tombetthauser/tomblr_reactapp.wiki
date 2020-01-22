
# Sample State Shape

***

```javascript
{
  entities: {
    blogs: {
      1: {
        id: 1,
        title: "bluebirds like blueberries",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "bluebirds are more like fruit",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        authoredChirpIds: [1, 3],        
      },
      25: {
        id: 25,
        username: "blue_toucan",
        authoredChirpIds: [2],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    posts: {
      10: {
        likerId: 11,
        chirpId: 1,
      },
      11: {
        likerId: 25,
        chirpId: 1,
      },
      12: {
        likerId: 25,
        chirpId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```

***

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

• index on  `id, unique: true` <br/>
• index on  `username, unique: true` <br/>
• index on  `email, unique: true` <br/>
• index on  `session_token, unique: true` <br/>

***

## `blogs`

| Column Name       | Data Type | Details                         |
|-------------------|-----------|---------------------------------|
| `id`              | integer   | not null, indexed, primary key  |
| `name`            | string    | not null, indexed, unique       |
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
| `author_id`       | integer   | not null, indexed, foreign key  |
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