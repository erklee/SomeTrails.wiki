# Frontend routes
* `/`
  * `splash`

* `/login` 
  * `Sessionform`

* `/signup`
  * `Sessionform`

* `/feed`
  * `ReviewIndex`
     * `ReviewIndexItem`
  * `RatingIndex`
     * `RatingIndexItem`

* `/trails`
  * `TrailIndex`

* `/trails/:trailId` 
  * `TrailShow`

* `users/:userId` 
  * `ReviewIndex`
     * `ReviewIndexItem`
  * `RatingIndex`
     * `RatingIndexItem`

* `reviews/new` 
  * `ReviewForm`

* `reviews/:reviewId`
  * `ReviewShow`

* `reviews/:reviewId/edit`
  * `ReviewForm`

* `ratings/new` 
  * `RatingForm`

* `ratings/:ratingId`
  * `RatingShow`
- Show the ratings

* `ratings/:ratingId/edit`
  * `RatingForm`
- Form for ratings

