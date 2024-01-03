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
## Reviews

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a list of the reviews
  * When I'm on the `/stickers/id page:
    * I can view the most recent reviews.
      * So that I can read and interact with the most recent reviews.

### Create Reviews

* As a logged in user, I want to be able to post new reviews.
  * When I'm on the `/stickers/id` page:
    * I can click on the review and create a review
      * So that I can create a review on a sticker

### Updating Reviews

* As a logged in user, I want to be able to edit my reviews by clicking on a pop up with the edit option.
  * When I'm on the `/stickers/:id` pages:
    * If I’m a logged in user, I should click on an edit button to edit the reviews I’ve made. 
    	* So that I can edit my reviews if I need to.

### Deleting Reviews

* As a logged in user, I want to be able to delete my review by clicking a pop up with the delete option.
   * When I'm on the `/stickers/:id` pages:
    * If I’m a logged in user, I should click on a popup option to delete the reviews I’ve made. 

## Favorites

###  Add Favorite Stickers

* As a logged in user, by clicking on the “Favorites” button I want to be able to add stickers to favorites.
* When I'm on the `/` or `/stickers/:id` pages:
* If there are any stickers that I would like to add I can click on the favorite button to add to a list of favorite stickers.

### View Favorite Stickers

* As a logged in user, by clicking on a “Favorites” button, I want to be able to view all my stickers.
	* When I’m on the ‘/favorite page:
	 	* I want to be able to view stickers that I favorired

### Delete Favorite Stickers
* As a logged in user, by clicking on a “Favorites” button, I want to be able to view all my stickers, with a button that gives the option to delete.

	* When I’m on the ‘/favorite’ page:
		*An option to delete stickers from my favorite is available

## Carts

###  Add Stickers to Cart

* As a logged in user, by clicking on the “Add to Cart” button I want to be able to add stickers to cart.
* When I'm on the `/` or `/stickers/:id` pages:
* If there are any stickers that I would like to add I can click on the “Add to Cart” button to add to cart.

### View Stickers in Cart

* As a logged in user, by clicking on a “Add to Cart” button, I want to be able to view all my stickers.
	* When I’m on the ‘/cart page:
	 	* I want to be able to view stickers that I add to cart.

### Delete Stickers in Cart
* As a logged in user, by clicking on a “Add to Cart” button, I want to be able to view all my stickers, with a button that gives the option to delete.

	* When I’m on the ‘/cart page:
		*An option to delete stickers from my cart is available
