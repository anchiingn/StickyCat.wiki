# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Sticker

### Viewing Stickers

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent stickers.
   * When I'm on the home(`/`) page:
     * I can view sticker posted in the order of most recent first.
      * So that I can see the recent sticker that may interest me.

* As a logged in _or_ logged out user, I want to be able to view a specific sticker.
     When I'm on the `/stickers/:id` page:
      * I can view the content of the sticker.

* As a logged in user I want to be able to see a list of all of the stickers I have created.
   * When I am on the `/stickers/current` page:
     * I can view all of the stickers that I have created.

### Create Stickers

* As a logged in user, I want to be able to post new stickers. 
   * When I'm on the /new-sticker page:
      * I can write, add image of sticker, and submit a new sticker.
      	* So that I can share my sticker for other to see and purchase.

### Updating Stickers

* As a logged in user, I want to be able to edit my stickers by clicking an Edit button associated with the sticker.
  * When I'm on the `/stickers/:id`, or `/stickers/current` pages:
    * I can click "Edit" to make permanent changes to stickers I have posted.
    	* So that I can fix any errors, reword, or reupload image any of my stickers. 

### Deleting Questions

* As a logged in user, I want to be able to delete my stickers by clicking a Delete button associated with the sticker.
  * When I'm on the `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Delete" to permanently delete a sticker I have posted.
    	* So that if I have no longer interest nor want to share with the other I can easily remove it.
## Comments

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view a list of the comments
  * When I'm on the `/stickers/id page:
    * I can view the most recent comments.
      * So that I can read and interact with the most recent comments.

### Create Comments

* As a logged in user, I want to be able to post new comments.
  * When I'm on the `/stickers/id` page:
    * I can click on the comment and create a comment
      * So that I can create a comment to a sticker

### Updating Comments

* As a logged in user, I want to be able to edit my comments by clicking on a pop up with the delete option.
  * When I'm on the `/stickers/:id` pages:
    * If I’m a logged in user, I should click on an edit button to edit the comments I’ve made. 
    	* So that I can edit my comments if I need to.

### Deleting Comments

* As a logged in user, I want to be able to delete my comment by clicking a pop up with the delete option.
   * When I'm on the `/stickers/:id` pages:
    * If I’m a logged in user, I should click on a popup option to delete the comments I’ve made. 

