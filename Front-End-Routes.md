* Root
    * App
        * NavBar
        * (main component goes here)
        * Footer
The following routes, defined in App, will render components between NavBar and Footer.

* /
    * Homepage
* /login
    * SessionForm
* /signup
    * SessionForm
* /charts
    * SongIndex
        * SongIndexItem
* /songs/:songId
    * Song show page
    * Song's annotation index
    * Song comment index

* /users/:userId
    * ProfileComponent
    * SongIndex
    * AnnotationsIndex
    * CommentsIndex

