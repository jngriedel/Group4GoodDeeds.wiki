# /log-in
This page displays the log-in form with email and password, as well as the demo user log-in and sign-up options
 * GET /log-in
 * POST /log-in
# /log-out
This route will log the user out and redirect to the login page
 * POST /log-out
# /sign-up
This page displays the sign-up form with email, password and confirmed password.
 * GET /sign-up
 * POST /sign-up
# /
This page is the home/landing page that displays the nav bar for my deeds and the log-in/log-out button. The body contains the full list of deeds, each with a link that redirects to that deed's page. 
 * GET /
# /mydeeds
This page displays all the deeds that the user has left a review for in a table, as well as the karmas in a side bar. The table columns include the deed, deed emoji, the karma it is included in, the status, and the review. From this page a user can view all of their reviews, add deeds to a karma, create a new karma, edit a review for a deed, and navigate to the edit karma page.
 * GET /mydeeds
 * POST /mydeeds    ///for creating a new karma
 * PUT /mydeeds/:deedId  /// for editing a review
 * DELETE /mydeeds/:deedId    /// for deleting a review
# /deeds/:deedId
This page displays the information for a deed, including it's associated emoji, a description for the deed, all reviews for the deed, and it's average rating.
 * GET /deeds/:deedId
 * POST /deeds/:deedId  //for creating a review for this Deed  (will add deed to Mydeeds)
# /karmas
This page displays all the karmas that a user has created in a table, and allows the user to edit the names of the karmas, or delete them. 
 *GET /karmas
 * PUT /karmas/:karmaId  /// for editing a karma name
 * DELETE /karmas/:karmaId   /// for deleting a karma