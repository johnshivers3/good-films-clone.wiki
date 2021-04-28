# MVP List

## 1. New account creation, log in, log out, and guest/demo login
* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Users can't make a collection, review or log watch status without logging in
* Logged in users directed to profile page which displays collections, past reviews, and an 'to watch' list. (potential for recommendations)
* Logged out users are directed to a page displaying a top ten list, recently added, genres and search features.

## 2. Hosting on Heroku

## 3. Movies
* Model has reviews, name, director, actors, release date, and movie poster image. 
* Users cannot add movies.
* Model will track 'will watch' and 'have watched' from users. 
* Include a thumbs up and thumbs down vote. 

## 4. Users
* Logged in users will have first name, last name, username, email, password, and an array for thumbs up and thumbs down. 
* Logged in Users can review movies as well as put them onto a 'watched' or 'to watch' list. 
* Users can edit their own reviews. 
* Tracks collections
* User has a public facing page that would have collections (if public), reviews... 

## 5. Reviews
* Logged in users can add/edit/delete one review per movie.
* Reviews viewable publicly. 
* Sort reviews by rating, date etc... 
* Properties include: ReviewerId, Description, Rating (1-5), DateCreated.
* Review will be written on its own `/review-entry`

## 6. Collections
* Logged in users can have collections of movies where the user creates the title.
* Options for public or private.

## 7. Production README 
* Brief explanation of what the app is and does.
* How to start development environment
* Technologies used
* Link to live site
* Link to Wiki docs
* Discussion of two features that show off the team's technical abilities
* Discussion of both challenges faced and the way the team solved them
* Code snippets to highlight the best code

## 8. Bonus Features
* Integrate a movie API
* Integrate review writing into the Movie page itself with AJAX.
