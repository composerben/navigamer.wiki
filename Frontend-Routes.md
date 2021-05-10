# User-facing routes

# ```/login```
### Log in page
This page displays a log in form.
* ```GET /login```
* ```POST /login```

# ```/signup```
### Sign up page
This page displays a signup form.
* ```GET /signup```
* ```POST /signup```

# ```/```
### Home page
This page displays the ten most recently reviewed games. Will also display a nav bar with login/signup/logout buttons. Each game has a rating, picture, and the game name showing in the game's card.
* ```GET /```

# ```games/add-games```
### Add Game Page
This page displays a form that allows a logged in user to add a game that is not already part of our database.
* ```POST games/add-games```
* ```GET games/add-games```

# ```/games/:id```
### Specific Game Page
This page displays a game and allows a logged in user to specify if they have played/want to play this game, add it to one of their gameshelves, and write a review.
* ```GET /games/:id```
* ```POST /games/:id```
* ```POST user/:id/gamshelves/:id```
* ```POST /game-to-gameshelves```

# ```/games/:id/add-review```
### Game Review Page
This page displays a form to review a game
* ```POST /games/:id/add-review```
* ```GET /games/:id/add-review```

# ```/user/:id/gameshelves```
### Gameshelves
This page displays all gameshelves of a logged in user. Here they can add a new gameshelf or remove/edit an existing one.
* ```GET /gameshelves/:userId```
* ```DELETE /gameshelf/:id```

# ```/gameshelf/:id```
* ```GET /gameshelf/:id```
* ```POST /game-to-gameshelves```
* ```PUT /gameshelf/:id```
* ```DELETE /gameshelf/:id```

# ```/add-gameshelf```
### Add A Gameshelf Page
This page displays a form that allows a logged in user to add a new gameshelf.
* ```POST /gameshelf/:id```
* ```GET /add-gameshelf```