# /log-in
 * GET /log-in
 * POST /log-in
# /sign-up
 * GET /sign-up
 * POST /sign-up
# /
 * GET /
# /mydeeds
 * GET /mydeeds
 * POST /mydeeds    ///for creating a new karma
 * PUT /mydeeds/:deedId  /// for editing a review
 * DELETE /mydeeds/:deedId    /// for deleting a review
# /deeds/:deedId
 * GET /deeds/:deedId
 * POST /deeds/:deedId  //for creating a review for this Deed  (will add deed to Mydeeds)
# /karmas
 *GET /karmas
 * PUT /karmas/:karmaId  /// for editing a karma name
 * DELETE /karmas/:karmaId   /// for deleting a karma