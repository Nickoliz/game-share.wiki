The app components will have the following structure:

* Root
  * Browser Router
      * App
        * NavBar
        * Main

The following will render in the App between NavBar and Footer:

* /
  * Homepage Component

* /login
  * Login Component

* /signup
  * Signup Component

* /boardgames/:id
  * Displays single board game page

* /boardgames/:category
  * Displays a grid of board games by category

* /user/:id
  * Displays user details and information on collections

* /user/:id/collection
  - Displays a grid of board games in users collection
