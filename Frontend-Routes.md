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
  * Renders games by category with fetch to Boardgame Atlas API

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

## Offer
*/offer/:username/:id
  * Offer page for :username's instance of board game (:id)
