
### Authentication API

- **Register User**
    - Endpoint: `/api/auth/register`
    - Method: `POST`
    - Description: Registers a new user.

- **Login User**
    - Endpoint: `/api/auth/login`
    - Method: `POST`
    - Description: Authenticates a user and returns a JWT token.

### Booking API

- **Create Booking**
    - Endpoint: `/api/bookings`
    - Method: `POST`
    - Description: Creates a new booking for a lecture hall.

- **Get Bookings**
    - Endpoint: `/api/bookings`
    - Method: `GET`
    - Description: Retrieves all bookings.

- **Cancel Booking**
    - Endpoint: `/api/bookings/{bookingId}`
    - Method: `DELETE`
    - Description: Cancels a booking.

### Lecture Hall API

- **Add Lecture Hall**
    - Endpoint: `/api/halls`
    - Method: `POST`
    - Description: Adds a new lecture hall.

- **Get Lecture Halls**
    - Endpoint: `/api/halls`
    - Method: `GET`
    - Description: Retrieves all lecture halls.

