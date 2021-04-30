# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Collections
* A logged in user may add any movie to one of their collections by clicking on an 'Add to collection?' button without causing a refresh/redirect.
  * `POST /api/moviesCollections/:movieId/:collectionId`

## Reviews
* A logged in user can create/edit a review with only creating/editing a rating whenever a movie is visible with visible confirmation without causing a refresh/redirect. For an unreviewed movie, a user will see five light grey stars, with each one clickable denoting the rating choice.

  * `POST /api/reviews/:id`
  * `PUT /api/reviews/:id`
  * `DELETE /api/reviews/:id`

