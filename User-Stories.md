# Users Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the ```/signup``` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the ```/login``` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy (but not too easy) to find and clear button on both the ```/signup``` and ```/login``` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the ```/signup``` or ```/login``` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the most recently reviewed games.
      * So that I can easily log out to keep my information secure.


## Games

### Create New Games
* As a logged in user, I want to be able to add new games to site.

  * When I'm on the ```/add-game``` page:
    * I can create and submit a game 
      * So that I can have a game that didn't exist on the site yet

### Viewing Games
* As a logged in or logged out user, I want to be able to view a selection of the highest rated games. (Most recently added/reviewed)

  * When I'm on the ```/games``` page:
    * I can view the top ten upvoted games.
      * So that I can read about the highest rated games on the site.

* As a logged in or logged out user, I want to be able to view a specific game and its associated reviews and ratings.

  * When I'm on the ```/games/:id``` page:
    * I can view the game synopsis, as well as the associated reviews and ratings.
      * So that I can read about the game and rate it myself if I so desire.


## Gameshelf

### Create Gameshelf
* As a logged in user, I want to be able to create a gameshelf on my account.

  * When I'm on the ```/add-gameshelf``` page:
    * I can create a new collection of games
      * So that I can organize the games that I like

### Edit Gameshelf
* As a logged in user, I want to be able to edit a gameshelf that I've created.

  * When I'm on the ```/user/:id/gameshelves``` page:
    * I can click "Edit" to edit my gameshelf
      * So that I can make changes to (add or remove games from) a gameshelf that I have previously created

### Delete Gameshelf
* As a logged in user, I want to be able to delete a gameshelf I've created.

  * When I'm on the ```/user/:id``` page:
    * I can click "Delete" to delete my gameshelf
      * So that I can delete a gameshelf that I no longer want

### View Gameshelf
* As a logged in user, I want to be able to view any gameshelf
* As a logged out user, I want to not be able to view any gameshelves


## Reviews

### Create Review
* As a logged in user, I want to be able to write a review for any game
  
  * When I'm on the ```/games/:id``` page:
    * I can click "Add Review" to write a review for the game
      * So that I can review the game that I want to review

  * When I'm on the ```/games/:id/add-review``` page:
    * I can write a review and click "Submit Review" to submit a review for the game
      * So that I can submit my review for the game that I want to review

### Updating Game Reviews
* As a logged in user, I want to be able to edit my previous reviews and ratings by clicking an Edit button associated with the game anywhere that game appears.

  * When I'm on the ```/games/:id``` page:
    * I can click "Edit Your Review" to make permanent changes to the game I have reviewed.
      * So that I can fix any errors I make in my game reviews.

### Deleting Game Reviews
* As a logged in user, I want to be able to delete my previous reviews and ratings by clicking a Delete button associated with the game anywhere that game appears.

  * When I'm on the ```/games/:id``` page:
    * I can click "Delete Review" to delete the reviews of the games I have reviewed.
      * So that I can delete my game reviews.


## Status
* As a logged in user, I want to be able to specify whether or not I've played a specific game

  * When I'm on the ```/games/:id``` page:
    * I can click "Have Played" to add this game to a list of games that I have played
      * So that I can keep track of all the games I have played
    * If I have clicked "Have Played", I can then click "Have Not Played" to remove the game from the list of games that I have played
      * So that I can remove any games that I haven't actually played

## Bonus

### Share Gameshelf
* As a logged in user, I want to be able to share a gameshelf that I have created.

  * When I'm on the ```/user/:id/gameshelf``` page:
    * I can click on "Share Gameshelf" to get a pasteable link

### Randomizer
* As a logged in user, I want to be able to click on a link to send me to a random game's page

### Likes/Dislike
* As a logged in user, I want to be able to like and dislike games

### Search
* As a logged in or out user, I want to be able to search for games

### Reality Check
* As a logged in user, I want to be able to check if a game is real against the database

### Games Played
  * When I'm on the ```/user/:id/games-played``` page:
    * I can see all the games I've played
    * I can click on a game to go to its game page
      * So that I can view the games I've played and their related pages