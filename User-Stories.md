# Users 

### Sign Up
* As a new and incoming user, I want to be able to sign up for the website using a sign-up form.
  * When I'm on the `'/signup'` page:
    * I would like to be able to enter my firstName, lastName, email, password, and confirm password in a clear and easy to follow form.
    * Upon creating my new profile I would like to be logged in && like to able to see the `/main-page` with my name up top as a confirmation.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Logging in
* As a recurring user, I want to be able to login for the website using a login form.
  * When I'm on the `/main-page` page:
    * I would like to be able to enter my email && password in a clear and easy to follow form (with a login button) on the top right.
    * Upon logging in I would like to be able to see the `/main-page` with my name up top as a confirmation.
  * When I enter invalid data on the login form:
    * I would like to see 'INCORRECT PASSWORD' if password doesn't match the email.
    * I would like to see 'INCORRECT EMAIL' if email doesn't exist.

 
### Logging out
* As a recurring user, I want to be able to log out from the website using logout button.
  * When logout button is clicked:
    * I would like to be able to be redirected to `/main-page`.
    
### Guest User
* As a GUEST user, I want to be able to view the website but NOT edit anything.
  * I will know that I am a Guest User because it will say WELCOME GUEST USER && the login as well as the signup options will be visible. 

# Movies (FUNCTIONALITY OF PAGE)

### 

# Reviews

### Create Review
* As a recurring user I want to be able to write a review for a movie.
  * When I'm on `/movies/:id` page 
    * I can click on a REVIEW-MOVIE button it that takes me to `/review` page where I can fill out my review, with movie auto-populated.
       * If I click SUBMIT REVIEW button it takes me to the `/movies/:id`;
       * If I click CANCEL button it takes me to `/movies/:id`
    * I can click on a THUMBS-UP button || a THUMBS-DOWN button.

### Delete Review
* As a logged in user I want to be able to delete a review for a movie that I have written.
  * When I'm `/movie/:id` or my `/user/:id` and see my own review:
    * I can click on a EDIT/DELETE button that takes me to `/review/:id` page where I can delete it.
       * If I click SUBMIT REVIEW button it takes me back to previous screen.
       * If I click CANCEL button it takes me to back to previous screen.

### Edit Review
* As a recurring user I want to be able to edit a review for a movie that I have written.
  * When I'm `/movie/:id` or my `/user/:id` and see my own review:
    * I can click on a EDIT/DELETE button that takes me to `/review/:id` page where I can Edit it.
       * If I click SUBMIT REVIEW button it takes me back to the previous screen
       * If I click CANCEL button it takes me back to the previous screen


# Collections

### Create Collection
* As a recurring user I want to be able to create a collection of movies.
  * When I'm on my `/${profile}` page on 
    * I can click on a CREATE-COLLECTION button it that takes me to `/collection` page where I can create a collection using a form.
       * If I click SUBMIT COLLECTION button it takes me to '/${profile}' to view my collections.
       * If I click CANCEL button it takes me to '/${profile}' without saving changes.

### Delete Collection
* As a recurring user I want to be able to delete collection that I have created.
  * When I'm on `/${profile}` page 
    * I can click on a EDIT/DELETE button it that takes me to `/collection` page where I can EDIT my previous collection or DELETE it.
       * If I click SUBMIT COLLECTION button it takes me to '/${profile}' to view changes
       * If I click CANCEL button it takes me to '/${profile}' without saving changes.

### Edit Collection
* As a recurring user I want to be able to edit a collection that I have created.
  * When I'm on `/${profile}` page 
    * I can click on a EDIT/DELETE button it that takes me to `/collection` page where I can EDIT my previous review or DELETE it.
       * If I click SUBMIT COLLECTION button it takes me to my '/${profile}' to view changes.
       * If I click CANCEL button it takes me to '/${profile}' without saving changes.

## View SITE
* As a recurring user OR a guest I want to be navigate through the site and see all the movies, its individual page and the main page.
  * As a recurring user OR a guest I want to be see all reviews for all movie that have been written in DATE order.
     * I want to be able to navigate through the reviews.
