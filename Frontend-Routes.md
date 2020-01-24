## Component Organization
```
<Root />
   <App />
      <Navbar />
      ... (Route-Specific Component)
      <Footer />
```
## Front End Routes

```
"/"                      <Splash Page />
```
```
"/login"                 <SessionForm />
"/signup"                <SessionForm />
"/feed"                  <PostIndex /> ... <PostIndexItem>
```
```
"/blogs/new"             <BlogForm />
"/blogs/:blogId"         <BlogShow />
"/blogs/:blogId/edit"    <BlogForm />
```
```
"/posts/new"             <PostForm />
"/posts/postId"          <PostShow />
"/posts/:postId/edit"    <PostForm />
```