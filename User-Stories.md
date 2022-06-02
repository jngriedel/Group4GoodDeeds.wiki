# Users

## Log in
* As a user I should be able to log in with a "Log In" button and remain logged in as my user credentials
* If I enter the incorrect credentials, I should be asked to correct my credentials
* As a logged in user, I should be able to see my personal information presented throughout the website, such as my deeds and reviews
## Sign Up
* As an unregistered user I should be able to sign up with a "Sign Up" button on the log in page
* As an unregistered user I should be able to enter my credentials and create an authenticated profile with email and password
## Demo User
* As an unregistered user I should be able to click the "Demo User" button on the log-in page
* As a Demo User I should have all the same permissions as a registered user

## Log out
* As a logged in user I should be able to log out with a "Log Out" button presented on the nav bar
* As a logged out user I should not be able to do any CRUD operations with karmas and deeds
## Arriving At Homepage
* As a user I should be able to access the homepage with the "Home" button presented on the nav bar
* The default root URL should bring me to the landing page and present all elements as intended

# Deeds

## Rate
* As a logged in user I would like to be able to rate a deed
    * When I'm on the deeds/:id page I should see the deeds information including title, inventor, current average rating, description, user status, and emoji
    * I should be able to see the reviews
    * I should be able to rate the deed without writing a review using the star system rating
* As an unregistered user if I attempt to rate it will redirect to login page

## View Inventor
* As an unregistered or registered user I would like to view the inventor of the deed
    * When I'm on the inventor/:id page I should see the picture of the inventor, the inventor's bio, list of inventor's deeds.

## View All Reviews
* As unregistered or registered user I would like to view all the reviews of a deed
* As a registered user I would like to view all the reviews I've left

# Karmas

## Create New Karma
* As a registered/logged-in user I would like to be able to create new Karmas
    * when I'm on the /mydeeds page I should be able to create the new karma by clicking the "new karma" button and using the input box and submit button
    * Once the karma is submitted it should be listed in the karma list immediately 
    * As an unregistered user, I should not be able to access the /mydeeds route, and should instead be redirected to the login page.



## Edit Karma Lists
* As a registered/logged-in user I should be able to click on the karma in the list to update the table to the deeds within the karma
    * Add Deed to Karma
      * As a registered/logged-in user on the /mydeeds page I should be able to click edit on a deed and select the karma that I want to add that deed to
      * As an unregistered user it should redirect to the log-in page
    * Delete Deed From Karma
      * As a registered/logged-in user on the /mydeeds page I should be able to click edit on a deed and select the karma that I want to remove that deed from


## Edit Karma Name
* As a registered/logged-in user I should be able to click on the edit button to update the name of any of the karmas
    * Clicking on the button should take me to a page that I can see all the karmas in the table with rename buttons next to them


## Remove Karma
* As a registered/logged-in user I should be able to click on the edit button to bring up the list, and then click the X next to the karma name to remove any of the karmas
* As an unregistered user it should redirect to the log-in page

# Reviews

## Create New Review
* As a registered user I should be able to create a review from both the deed and mydeeds page
    * When clicking the write a review button I be presented with a form to write a review.
* As an unregistered user it should redirect to the log-in page

## Edit Review
* As a registered user I should be able to edit a review that I've written from the mydeeds page
* As an unregistered user it should redirect to the log-in page

## Remove Review
* As a registered user I should be able to remove a review that I've written from the mydeeds page that will also remove it from the deed
* As an unregistered user it should redirect to the log-in page


# Statuses
##Set/Change Status
*As a registered user I should be able to set and change the status of a deed using the status selector below a deed.
