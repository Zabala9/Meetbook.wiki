## HTML
- `GET /` - Frontend index

## API Endpoints

__`users`__
- `GET /api/users/:id` - returns the user profile
- `POST /api/users` - sign up

**`session`**
- `POST /api/session` - log in
- `DELETE /api/session` - log out

**`posts`**
- `GET /api/posts` - returns main page with different posts
- `GET /api/posts/:id` - returns a post
- `POST /api/posts` - create a post
- `PATCH /api/posts/:id` - edit a post
- `DELETE /api/posts/:id` - delete a post

**`likes`**
- `POST api/likes` - like a posts
- `DELETE api/likes/:id` - remove a like

**`comments`**
- `GET /api/posts/:id/comments` - returns all the comments for an especific post
- `POST /api/comments` - create a comment
- `PATCH /api/comments/:id` - edit a comment
- `DELETE /api/comments/:id` - delete a comment