## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints


### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `users`
* `GET /api/users/:id` - get user info
* `POST /api/users` - add new user

### `locations`
* `POST /api/locations` - create new place
* `GET /api/locations/:id` - show place info
* `PATCH /api/locations/:id` - edit place info
* `DELETE /api/locations/:id` - delete place info

### `location_visits`
* `POST /api/location_visits/` - add new Visit to location
* `DELETE /api/location_visits/:id` - remove Visit from location

### `location_lists`
* `POST /api/location_list` - add new list
* `DELETE /api/location_list/:id` - remove list

### `location_listing`
* `POST /api/location_listing` - add location to list
* `DELETE /api/location_listing/:id` - remove location from list