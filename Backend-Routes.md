 ### `Listings routes`
* `GET /listings` - fetch all listings
* `POST /listings` - create a new listing
* `GET /listings/:id` - fetch a specific listing by ID
* `PUT /listings/:id` - update a specific listing by ID
* `DELETE /listings/:id` - delete a specific listing by ID

 ### `Favorites Routes (nested within User Routes)`
* `GET /users/:user_id/favorites` - fetch all favorites for a specific user
* `POST /users/:user_id/favorites` - create a new favorite for a specific user
* `GET /users/:user_id/favorites/:id` - fetch a specific favorite for a specific user by ID
* `PUT /users/:user_id/favorites/:id` - update a specific favorite for a specific user by ID
* `DELETE /users/:user_id/favorites/:id` - delete a specific favorite for a specific user by ID

 ### `Search route`
* `GET /search` - search for listings

 ### `Google Maps route`
* `GET /maps` - fetch data for Google Maps display