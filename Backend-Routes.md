# Backend Routes

## API Endpoints
***
**_users_**
* GET /api/users - returns user who created ratings
* POST /api/users - sign up

**_session_**
* POST /api/session - log in
* DELETE /api/session -log out

**_businesses_**
* GET /api/businesses - returns relevant business (filtered by data)
* GET /api/businesses/:id - returns a business
* POST /api/businesses - creates a business
* PATCH /api/businesses/:id - edit a business
* DELETE /api/businesses/:id - remove a chirp

**_ratings_**
* GET /api/ratings - returns relevant business (filtered by data)
* GET /api/ratings/:id - returns a rating
* POST /api/ratings - creates a business
* PATCH /api/ratings/:id - edit a business
* DELETE /api/ratings/:id - remove a business
