
### Prerequisites

- Node.js (>= 14.x)
- Java (>= 11)
- MySQL (>= 8.x)
- Docker (optional, for containerization)

### Backend Setup

1. **Clone the repository**:
    ```sh
    git clone https://github.com/RuwanPradeep0/VenueVista.git
    cd lecture-hall-booking-system
    ```

2. **Build and run the backend**:
    ```sh
    cd backend
    ./mvnw clean install
    ./mvnw spring-boot:run
    ```

### Frontend Setup

1. **Navigate to the frontend directory**:
    ```sh
    cd frontend
    ```

2. **Install dependencies and start the frontend**:
    ```sh
    npm install
    npm start
    ```

### Database Setup

1. **Set up the MySQL database**:
    - Import the provided SQL scripts in the `database` directory to set up the database schema and initial data.
