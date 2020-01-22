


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

***
***

# Sample State Shape

***

```javascript
{
  entities: {
    blogs: {
      1: {
        id: 1,
        title: "My Cats",
        description: "Pictures and words about my hundreds and hundreds of cats."
        bannerPicUrl: "https://pmcdeadline2.files.wordpress.com/2019/12/cats-2-1.jpg?w=681&h=383&crop=1](https://pmcdeadline2.files.wordpress.com/2019/12/cats-2-1.jpg?w=681&h=383&crop=1)",
        authorId: 7,
      },
      2: {
        id: 2,
        title: "The Dogs of App Academy",
        description: "Updates on all the dog business in the App Academy offices."
        bannerPicUrl: "https://www.robotbutt.com/wp-content/uploads/2017/02/McGruff-Sad-e1487161420709.jpg",
        authorId: 4,
      },
      3: {
        id: 3,
        title: "Run Away with me Ed Norton",
        description: "All my favorite pictures of Edward Norton. I just feel like we'd probably get along."
        bannerPicUrl: "https://i.ytimg.com/vi/ah8Vjbs3JsM/maxresdefault.jpg",
        authorId: 2,
      }
    },
    users: {
      25: {
        id: 1,
        username: "Tom Betthauser",
        email: "tobetha@angelfire.com",
        picUrl: "https://nevalalee.files.wordpress.com/2016/05/itchy-and-scratchy-1.jpg",
        authoredBlogs: [8, 7],     
        authoredPosts: [13, 20, 29, 40],   
      }
      25: {
        id: 5,
        username: "Michael Powell",
        email: "powerpowell@geocities.com",
        picUrl: "https://miro.medium.com/max/1000/1*BgAt28yB2MmAqAE2JzqijQ.jpeg",
        authoredBlogs: [3],     
        authoredPosts: [2, 5, 9],   
      }
      11: {
        id: 6,
        username: "Garon Hock",
        email: "gman9000@hotmail.net",
        picUrl: "http://www.planet-science.com/umbraco/ImageGen.ashx?image=/media/80648/brain%20power_92242385.jpg&width=600&constrain=true",
        authoredBlogs: [6],     
        authoredPosts: [1, 4, 8, 10],     
      },
      25: {
        id: 2,
        username: "Joshua Graham",
        email: "grahamcrack@aol.com",
        picUrl: "https://www.macspharmacy.com/wp-content/uploads/2018/10/brain-power.jpg",
        authoredBlogs: [1, 10],     
        authoredPosts: [15, 3, 21],   
      }
    },
    posts: {
      14: {
        id: 14,
        title: "I really should be sleeping...",
        text: "I should be sleeping but I'm having too much fun writing my sample state shape.",
        picUrl: "https://i.dailymail.co.uk/1s/2019/06/10/16/14605822-0-image-a-71_1560178873368.jpg",
        authorId: 8,
      },
      15: {
        id: 15,
        title: "I used to know a Robert Frost poem?",
        text: "Who's woods are these? I dunno. He lives in that new condo though...",
        picUrl: "https://i.pinimg.com/originals/3f/42/e7/3f42e75d9c678b5e2fa9d5d98f58ee66.jpg",
        authorId: 1,
      },
      16: {
        id: 16,
        title: "The files are inside the computer?",
        text: "Be sure to make this dumb reference every time you have a question during pair programming!",
        picUrl: "https://i.ytimg.com/vi/my80ctydxGY/maxresdefault.jpg",
        authorId: 5,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username and/or password. Try again if you dare."],
    blogForm: ["Blog must have a title. What's the matter with you?"],
    postForm: ["Posts have to have a title AND a body. Cut that out."],
  },
  session: { currentUserId: 1 }
}
```

***