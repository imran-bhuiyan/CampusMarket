# CampusMarket

**CampusMarket** is a peer-to-peer marketplace mobile application designed for university students to buy and sell items within their campus community.

This project implements a vertical slice featuring authentication and a home feed, demonstrating the complete architecture from frontend to the database.

## Tech Stack

*   **Frontend:** React Native (Expo), Expo Router, React Native Paper, Lucide React Native
*   **Backend:** Express.js (Node.js)
*   **Database:** MySQL (mysql2/promise for raw queries)
*   **Authentication:** JWT + bcrypt

## Project Structure

*   `app/` - Expo Router pages (Frontend)
    *   `(auth)/` - Login & Registration screens
    *   `(tabs)/` - Main application tabs (Home, Admin, Sell, Profile)
*   `backend-express/` - Express.js backend API
    *   `controllers/` - Request handlers for endpoints
    *   `routes/` - API route definitions
    *   `middleware/` - Authentication and file upload middlewares
    *   `config/` - Database connection and init scripts
*   `services/` - Frontend API services for communicating with the backend
*   `contexts/` - React Contexts for global state (e.g., AuthContext)
*   `components/` - Reusable React Native UI components

## Running the Project Locally

### Prerequisites
*   Node.js 18+
*   MySQL (e.g., via XAMPP or Docker)
*   Expo Go app (for physical device) or Android Studio / Xcode (for emulators)

### Backend Setup

1.  Navigate to the Express backend directory:
    ```bash
    cd backend-express
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Set up your environment variables by creating a `.env` file (see `.env.example` if available), or use the default local configuration.
4.  Ensure MySQL is running on your machine.
5.  Start the Express server:
    ```bash
    npm run dev &
    ```
    *Note: The server will automatically attempt to initialize the database schema (`campus_market`) and tables upon startup.*

### Frontend Setup

1.  From the project root, install dependencies:
    ```bash
    npm install
    ```
2.  Start the Expo development server:
    ```bash
    npx expo start
    ```
3.  Press `a` to open in Android emulator, `i` for iOS simulator, or `w` for web. You can also scan the QR code with the Expo Go app.

### Seeding Demo Data

To populate the database with initial users and products:

```bash
cd backend-express
node seed.js
```

**Demo Account:**
*   Email: `demo@campus.edu`
*   Password: `password123`

## Documentation

For a more comprehensive breakdown of the design decisions, component usage, and API contracts, please refer to the detailed [DOCUMENTATION.md](./DOCUMENTATION.md) included in this repository.
