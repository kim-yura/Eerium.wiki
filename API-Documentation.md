API Documentation

Comments
A logged in user may delete one of their own Comments, removing it from the list of visible Comments without causing a refresh/redirect AND the user may add more comments, adding more to whatever story they might be commenting on AND the user may edit their own comments, changing/updating comments they previously posted.

DELETE /api/comments/:id
POST/api/comments/:id
PATCH/api/comments/:id

Likes
A logged in user can Like or REALLY LIKE a Story or Comment with visible confirmation without causing a refresh/redirect.

POST /api/stories/:id/likes
POST /api/comments/:id/likes
