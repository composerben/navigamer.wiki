# Users Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy (but not too easy) to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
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

  * When I'm on the /add-game page:
    * I can create and submit a game 
      * So that I can later write a review/add it to gameshelf

### Viewing Games
* As a logged in or logged out user, I want to be able to view a selection of the highest rated games. (Most recently added/reviewed)

  * When I'm on the /games page:
    * I can view the top ten upvoted games.
      * So that I can read about the highest rated games on the site.

* As a logged in or logged out user, I want to be able to view a specific game and its associated reviews and ratings.

  * When I'm on the /games/:id page:
    * I can view the game synopsis, as well as the associated reviews and ratings.
      * So that I can read about the game and rate it myself if I so desire.

### Updating Games
* As a logged in user, I want to be able to edit my previous reviews and ratings by clicking an Edit button associated with the game anywhere that game appears.

  * When I'm on the /games, /games/:id, or /users/:id/gameshelf pages:
    * I can click "Edit" to make permanent changes to games I have reviewed.
      * So that I can fix any errors I make in my game reviews.

## Gameshelf

### Create Gameshelf
* 