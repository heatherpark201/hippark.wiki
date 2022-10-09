# Backend Routes
## HTML

- `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users/:id` - user profile
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `spots`
- `GET /api/spots` - returns relevant spots (filtered by data/params)
- `GET /api/spots/:id` - returns spot


### `reservations`
- `POST /api/reservations` - make a reservation for a listing
- `PATCH /api/reservations` - edit a reservation
- `DELETE /api/reservations/:id` - cancel a reservation

### `reviews`
- `POST /api/reviews` - review a listing
- `DELETE /api/reviews/:id` - delete a review

