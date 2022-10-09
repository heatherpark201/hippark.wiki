# Global Components:
- NavHeader
   - Home
   - SearchBar
   - UserMenu

# Frontend Routes:
- `/`
   - Splash
      - SpotIndex
         - SpotIndexItem

- `/login`
   - SessionForm

- `/signup`
   - SessionForm

- `/spots`
   - SpotIndex (by location / filters)
      - SpotIndexItem
      - MapComponent

- `/spots/:spotId`
   - SpotShow
   - ReviewIndex (by spot)
      - ReviewIndexItem
   - CreateReservationForm (pre-filled based on search)

- `/trips`
   - ReservationIndex
      - ReservationIndexItem

- `/trips/:reservationId`
   - ReservationShow
   - Change button
   - Cancel button

- `/trips/:reservationId/edit`
   - EditReservationForm (pre-filled based on reservation)

- `reviews/new`
   - CreateReviewForm (only accessible after reservation end date)

- `reviews/:reviewsId/edit`
   - EditReviewForm (pre-filled based on review)

- `/users/reviews`
   - PendingReviews
   - ReviewIndex (by user)
      - ReviewIndexItem
      - Edit button
      - Delete button

- `/users/:userId`
   - ProfileComponent


