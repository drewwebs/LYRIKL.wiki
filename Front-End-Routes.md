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
* /users/:userId
    * ProfileComponent
    * SongIndex
    * AnnotationsIndex
    * CommentsIndex
* /annotations/new
    * AnnotationForm
* /annotations/:annotation_id
