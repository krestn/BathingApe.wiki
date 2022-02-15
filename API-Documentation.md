# API Documentation

## API-Routes

This web app uses the following API routes to dynamically update the page.

### User
* An authenticated user may create/edit and view their profile information without causing a refresh/redirect.
    * `GET /api/username`
    * `POST /api/username`


### Post
* An authenticated user may upload a new post and view all posts that they have created without causing a refresh/redirect.
    * `GET /api/posts`
    * `POST /api/posts`

* An authenticated user may view, delete, or edit a specific post that they have created by changing its caption.
    * `GET /api/posts/:postId`
    * `PUT /api/posts/:postId`
    * `DELETE /api/posts/:postId`

### Comments
* An authenticated user may create a new comment on any post. They can also view, edit, and delete a specific post that they have created without causing a refresh/redirect.
    * `GET /api/comments/:commentId`
    * `POST /api/comments/:commentId`
    * `PUT /api/comments/:commentId`
    * `DELETE /api/comments/:commentId`

* An authenticated user may create a new comment on any post. They can also view, edit, and delete a specific post that they have created without causing a refresh/redirect.
    * `GET /api/comments/:commentId`
    * `POST /api/comments/:commentId`
    * `PUT /api/comments/:commentId`
    * `DELETE /api/comments/:commentId`

### Likes

* When viewing a specific post, an authenticated user may view all likes associated with that specific post.
    * `GET /api/posts/:postId/likes`

* An authenticated user may create a like on any post. They can also remove likes that they have created on posts without causing a refresh/redirect.
    * `POST /api/likes/`
    * `DELETE /api/likes/:likeId`

### Follows

* When viewing a specific user profile, an authenticated see all users that follow that user and all users that user follows..
    * `GET /api/user/:postId/likes`

* An authenticated user may create a like on any post. They can also remove likes that they have created on posts without causing a refresh/redirect.
    * `POST /api/likes/`
    * `DELETE /api/likes/:likeId`
