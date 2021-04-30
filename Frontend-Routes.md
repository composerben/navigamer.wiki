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
This page displays the ten most recently reviewed games. Will also display a nav bar with login/signup/logout buttons. Each game has a rating, picture, and a bit of the most recent review showing in a card.
* ```GET /```

# ```/add-games```
### Add Game Page
This page displays a form that allows a logged in user to add a game that is not already part of our database.
* ```POST /add-games```

# ```/games/:id```
### Specific Game Page
This page displays a game and allows a logged in user to specific if they have/want to/haven't played this game, add it to their gameshelf, and write a review.
* ```GET /games/:id```
* ```GET /games/:id/add-review```
* ```DELETE /games/:id/review/:id```
* ```POST /gameshelf/:id```

# ```/games/:id/add-review```
### Game Review Page
This page displays a form to review a game
* ```POST /games/:id/add-review```

# ```/gameshelves/user/:id```
### Gameshelves
This page displays all gameshelves of a logged in user. Here they can add a new gameshelf or remove/edit an existing one.
* ```GET /gameshelf/:id```
* ```DELETE /gameshelf/:id```
* ```GET /add-gameshelf```

# ```/add-gameshelf```
### Add A Gameshelf Page
This page displays a form that allows a logged in user to add a new gameshelf.
* ```POST /gameshelf/:id```