# User Stories
## User
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form
* When I'm on the /signup page:
  * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form 
* When I enter invalid data on the sign-up form
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password)
  * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form
  * When I'm on the /login page
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages
    * I can click on a Demo User button to log me in and allow me access as a normal user

###Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site
    * I can log out of my account and be redirected to a page displaying recent Recipes
    * So that I can easily log out to keep my information secure

## 1. Recipes
### Create Recipes
* As a logged in user, I want to be able to create new Recipes
  * when I'm on /new-recipe page
    * I can write and submit a new recipe, with ingredient list, image, and description
### View Recipes
* As a logged in or logged out user, I want to be able to view a selection of the most recent Recipes.
  * When I'm on the /recipes (?home) page
    * I can view the most recent recipes, and the recipe of the day 
* As a logged in or logged out user, I want to be able to view a specific Recipes and its associated Reviews.
  * when I'm on the /recipes/id page
    * I can view the content of the Recipe, including ingredient list, rating, and description and reviews
### Update Recipes
* As a logged in user, I want to be able to edit my Recipes by clicking an Edit button associated with the Recipe anywhere that Recipe appears.
  * On /recipes, /recipes-id, /user/:id/recipes
    * I can click on Edit to make permanent changes to the recipe
### Delete Recipes
* As a logged in user, I want to be able to delete my Recipes by clicking on an Delete button 
  * On /recipes, /recipes-id, /user/:id/recipes
    * I can click Delete and a confirmation will appear before permanently deleting a recipe

## 2. Reviews
### Create Reviews
* As a logged in user, I want to be able to post new comments.
  * On /recipes-id,
    * click create a review
    * add a star rating and comment
### View Reviews
* As a logged in or logged out user, I want to be able to view a selection of the comments on Recipes
  * on /recipes-id
    * I can view the reviews on a recipe
### Update Reviews
* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review 
  * When I'm on the /recipes/:id,
    * I can edit and make permanent changes to my review
### Delete Reviews
* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the review
  * When I'm on the /recipes/:id,
    * I can click "Delete" to permanently delete a Comment I have posted

## Future Implementation
### Saved Recipes
### Generate Shopping List
### Search