# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews
* A logged in user may write a review for any game
* The user also selects a rating out of 10 for the game when submitting their review.
* The username, rating, and review gets added to the Game's page without causing a refresh/redirect.
  * ```POST /api/games/:id```

## Gameshelf
* A logged in user can add or remove games to their gameshelf and see their changes without causing a refresh/redirect.
* The user can also add gameshelves and swap between their different gameshelves without causing a refresh/redirect.
  * ```POST /api/user/:id```
  * ```GET /api/user/:id/gameshelf/:id```