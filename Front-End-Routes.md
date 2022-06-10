# /log-in
This page displays the log-in form with email and password, as well as the demo user log-in and sign-up options
 * GET /users/log-in
 * POST /users/log-in
# /log-out
This route will log the user out and redirect to the login page
 * POST /log-out
# /sign-up
This page displays the sign-up form with email, password and confirmed password.
 * GET /users/sign-up
 * POST /users/sign-up
# /
This page is the home/landing page that displays the nav bar for my deeds and the log-in/log-out button. The body contains the full list of deeds, each with a link that redirects to that deed's page. 
 * GET /
# /mydeeds
This page displays all the reviews that the user has left in a table, as well as the karmas in a side bar. From this page a user can view all of their reviews, add deeds to a karma, edit a review for a deed, and navigate to the edit karma page.
 * GET /mydeeds

# /karmastodeeds 
This route works in tandem with the /mydeeds page to allow users to add or remove deeds from a karma
* POST /karmastodeeds/:karmaId/:deedId // Places deed into karma
* POST /karmastodeeds/:karmaId/:deedId/delete // Removes deed from karma
# /deeds/:deedId
This page displays the information for a deed, including its title, a description of the deed, all reviews for the deed, and its average rating.
 * GET /deeds/:deedId
 * POST /deeds/:deedId  //for creating a review for this Deed  (will add deed to Mydeeds)
# /karmas
This page displays all the karmas that a user has created in a table, and allows the user to edit the names of the karmas, or delete them. 
 * GET /karmas  
 * POST /karmas //Creates a new karma
 * PUT /karmas/:karmaId  /// for editing a karma name
 * DELETE /karmas/:karmaId   /// for deleting a karma
# /reviews
Routes that allow posting, editing, and deleting review from other pages.
 * POST /reviews/:reviewId/edit  // for editing a review
 * POST /reviews/:reviewId // for deleting a review