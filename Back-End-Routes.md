# users
* `GET /api/users` - returns the user information, and all of the users' annotations, added songs, and comments
* `POST /api/users` - sign up
# session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
# songs
* `GET /api/songs` - returns a list of songs matching given params
* `POST /api/songs` - transcribe a new song
* `GET /api/songs/:id` - returns a song show page
* `PATCH /api/songs/:id` - returns a song's edit page
# annotations
* `GET /api/annotations/:id` - show's an annotation
* `PATCH /api/annotations/:id` - renders an edit form for an annotation
* `DELETE /api/annotations/:id` - delete's an annotation
# comments
* `GET /api/annotations/:annotation_id/comments` - show's all of an annotation's comments
* `PATCH /api/annotations/:annotation_id/comments` - renders a edit comment form for an annotation
* `POST /api/annotations/:annotation_id/comments` - renders a new comment form for an annotation
* `DELETE /api/songs/:annotation_id/comments` - delete's an annotation comment
* `GET /api/songs/:song_id/comments` - show's all of a song's comments
* `PATCH /api/songs/:song_id/comments` - renders a edit comment form for an song
* `POST /api/songs/:song_id/comments` - renders a new comment form for an song
* `DELETE /api/songs/:song_id/comments` - delete's a song comment

# likes
* `POST /api/annotations/:annotation_id/likes` - like an annotation
* `DELETE /api/annotations/:annotation_id/likes` - unlike an annotation
* `POST /api/comments/:comment_id/likes` - like an comment
* `DELETE /api/comments/:comment_id/likes` - unlike an comment
* `POST /api/songs/:song_id/likes` - like an song
* `DELETE /api/songs/:song_id/` - unlike an song