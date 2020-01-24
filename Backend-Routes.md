## HTML
```
GET / StaticPagesController#root
```
## API Endpoints

### users
```
GET  "/api/users" returns user information
POST "/api/users" signs up
```
### session
```
POST   "/api/session" logs in
DELETE "/api/session" logs out
```
### blogs
```
GET    "/api/blogs"     returns relevant blogs (filtered by data / params)
GET    "/api/blogs/:id" returns a blog
POST   "/api/blogs"     creates a new blog
PATCH  "/api/blogs/:id" edits a blog
DELETE "/api/blogs/:id" removes a blog
```
### posts
```
GET    "/api/posts"     returns relevant blog posts (filtered by data / params)
GET    "/api/posts/:id" returns a blog post
POST   "/api/posts"     creates a new blog post
PATCH  "/api/posts/:id" edits a blog post 
DELETE "/api/posts/:id" removes a blog post
```