# API Documentation

## API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features

## Comments
* A logged in user may delete one of their own Comments, removing it from the list of visible Comments without causing a refresh/redirect AND the user may add more comments, adding more to whatever story they might be commenting on AND the user may edit their own comments, changing/updating comments they previously posted.

    * DELETE /api/comments/:id

    * POST/api/comments/:id

    * PATCH/api/comments/:id

## Likes
* A logged in user can Like a Story or Comment with visible confirmation without causing a refresh/redirect. (Might add SUPER LIKE functionality later.)

    * POST /api/stories/:id/likes

    * POST /api/comments/:id/likes

## Follows
* A logged in user can Follow or un-Follow another user with visible confirmation without causing a refresh/redirect.

    * POST /api/users/:id/follows
    
    * DELETE /api/users/:id/follows/:id