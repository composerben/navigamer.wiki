# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews
* A logged in user may delete one of their own reviews, removing it from the Game's page without causing a refresh/redirect.
  * ```DELETE /api/game/:id```

## Gameshelf
* A logged in user can add or remove games to their gameshelf and see their changes without causing a refresh/redirect.
  * ```POST /api/gameshelf/:id```
  * ```DELETE /api/gameshelf/:id```