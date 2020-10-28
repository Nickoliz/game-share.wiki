The app components will have the following structure:

* Root
  * Browser Router
      * App
        * NavBar
        * Main

The following will render in the App between NavBar and Footer:

## Homepage
* /
  * Homepage Component

## Login
* /login
  * Login Component

## Signup
* /signup
  * Signup Component

## Boardgames
* /boardgames/:id
  * Displays single board game page

* /boardgames/:category
  * Displays a grid of board games by category

* /boardgames/collection/:user_id
  * Displays the users board game collection

* /boardgames/collection/:user_id/sale
  * Displays users board games listed for sale

* /boardgames/collection/:user_id/trade
  * Displays users board games listed for trade

* /boardgames/collection/:user_id/borrow
  * Displays users board games listed available to borrow

## Boardgame Atlas API
_External API for board game information_

* /atlas/trending
  * Displays top 30 trending board games
* /atlas/popular
  * Displays top 30 most popular board games
* /atlas/reddit
  * Displays the top 30 most discussed board games on Reddit in the last 7 days
* /atlas/boardgame/:id
  * Displays the board game page for specific board game by id from Board Game Atlas API.
* /user/:id
  * Displays user details and information on collections
* /user/:id/collection
  - Displays a grid of board games in users collection

## Offer
*/offer/:username/:id
  * Offer page for :username's instance of board game (:id)
