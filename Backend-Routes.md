# Backend Routes

## HTML
- `GET /` - Serves the static home page of the application.

## API Endpoints

### Users
- `POST /api/users` - Handles user sign up.

### Session
- `POST /api/session` - Manages user login.
- `DELETE /api/session` - Handles user logout.

### Reviews
- `GET /api/reviews` - Returns relevant reviews, filtered by parameters.
- `GET /api/reviews/:id` - Returns a specific review.
- `POST /api/reviews` - Allows creation of a new review.
- `PATCH /api/reviews/:id` - Enables editing of an existing review.
- `DELETE /api/reviews/:id` - Removes a specific review.

### Ratings
- `GET /api/ratings` - Returns relevant ratings, filtered by parameters.
- `GET /api/ratings/:id` - Returns a specific rating.
- `POST /api/ratings` - Allows creation of a new rating.
- `PATCH /api/ratings/:id` - Enables editing of an existing rating.
- `DELETE /api/ratings/:id` - Removes a specific rating.

### Trails
- `GET /api/trails` - Displays all trails.
- `GET /api/trails/:id` - Displays details of a specific trail.
