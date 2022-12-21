# HTML
* `Get /` - `StaticPagesController#root`




# users
* `Get /` - `StaticPagesController#root`
* `GET /api/users` - returns the user information (articles)
* `POST /api/users` - signup

# session
* `GET /api/session/new` - restore session
* `POST /api/session` - begin session (login)
* `DELETE /api/session` - end session (logout)

# articles
* `GET /api/articles/:id` - returns an article
* `GET /api/articles` - returns article subset (filtered either by keywords or categories)
* `POST /api/articles` - create an article
* `PATCH /api/articles/:id` - edit an article
* `DELETE /api/articles/:id` - delete an article

# comments
* `POST /api/comments` - create a comment
* `DELETE /api/comments/:id` - delete a comment

# likes
* `POST /api/likes` - like an article
* `DELETE /api/likes/:id` - unlike an article
