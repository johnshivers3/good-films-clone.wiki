# User-facing routes

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page gives the option to log in at the top right and displays five movies for each genre and a grouping for highly rated. There will be a navigation bar with login/signup or logout buttons. Each movie will have stars to create/edit a review and the ability to see the number of reviews and average rating of each movie. 

* `GET /`
* `POST /login`

## `/profile`

This is the users profile page and will show that user's collections and reviews. 

* `GET /profile/:id`
* `DELETE /profile/:id`

## `/create-reviews`

This page displays a form with which a logged in user can craft a new Review, as well as a navigation bar with login/signup or logout buttons.

* `GET /create-review`
* `POST /create-review`

## `/collection`

This page displays a form with which a logged in user can craft/edit/delete a Collection, as well as a navigation bar with login/signup or logout buttons.

* `GET /collection`
* `POST /collection`
* `PUT /collection/:id`
* `DELETE /collection/:id`

## `/fauxtweets/:id`

This page displays individual FauxTweets with associated FauxComments and FauxLikes, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the FauxTweet, this page also displays an update and delete button.  Logged in users can FauxLike the FauxTweet and FauxComments on this page, and can post FauxComments.  The logged in owners of those FauxComments can update or delete them.

* `GET /fauxtweets/:id`
* `POST /fauxtweets/:id/fauxlikes`
* `DELETE /fauxtweets/:id/fauxlikes`
* `POST /fauxtweets/:id/fauxcomments`
* `DELETE /fauxtweets/:id/fauxcomments`
