# MERN E-commerce Application

This is a full-stack e-commerce application built using the MERN (MongoDB, Express.js, React.js, Node.js) stack. It features a comprehensive shopping experience for users and an administrative panel for managing products and orders.

## Features

*   **User Authentication**: Secure user registration, login, and session management.
*   **Product Catalog**: Browse products with categories, filters, and search functionality.
*   **Product Details**: View detailed information about each product, including images, descriptions, and reviews.
*   **Shopping Cart**: Add, update, and remove items from the shopping cart.
*   **Order Management**: Place orders, view order history, and track order status.
*   **Payment Integration**: Secure payment processing (e.g., PayPal).
*   **Admin Panel**:
    *   Manage products (add, edit, delete).
    *   View and manage user orders.
    *   Manage application features.
*   **Image Upload**: Cloudinary integration for product image uploads.

## Technologies Used

**Frontend (Client)**:
*   **React.js**: A JavaScript library for building user interfaces.
*   **Vite**: A fast build tool for modern web projects.
*   **Redux Toolkit**: For state management.
*   **React Router DOM**: For client-side routing.
*   **Axios**: For making HTTP requests.
*   **Tailwind CSS**: A utility-first CSS framework for styling.
*   **Shadcn/ui**: Reusable UI components built with Radix UI and Tailwind CSS.

**Backend (Server)**:
*   **Node.js**: A JavaScript runtime environment.
*   **Express.js**: A fast, unopinionated, minimalist web framework for Node.js.
*   **MongoDB**: A NoSQL database for storing application data.
*   **Mongoose**: An ODM (Object Data Modeling) library for MongoDB and Node.js.
*   **JWT (JSON Web Tokens)**: For secure authentication.
*   **Bcrypt.js**: For password hashing.
*   **Cloudinary**: For cloud-based image storage and management.
*   **PayPal REST SDK**: For integrating PayPal payments.
*   **Dotenv**: For managing environment variables.
*   **Nodemon**: A utility that monitors for any changes in your source and automatically restarts your server.

## Prerequisites

Before you begin, ensure you have met the following requirements:

*   **Node.js**: [Download & Install Node.js](https://nodejs.org/en/download/) (which includes npm).
*   **Yarn** (optional, but used in scripts): `npm install -g yarn`
*   **MongoDB**: [Download & Install MongoDB](https://www.mongodb.com/try/download/community) or use a cloud-based service like MongoDB Atlas.
*   **Cloudinary Account**: [Sign up for Cloudinary](https://cloudinary.com/users/register/free).
*   **PayPal Developer Account**: [Sign up for PayPal Developer](https://developer.paypal.com/).

## Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/your-username/mern-ecommerce.git
    cd mern-ecommerce
    ```

2.  **Install root dependencies**:
    ```bash
    yarn install
    # or npm install
    ```
    This will install `concurrently` which is used to run both client and server simultaneously.

3.  **Install server dependencies**:
    ```bash
    cd server
    yarn install
    # or npm install
    cd ..
    ```

4.  **Install client dependencies**:
    ```bash
    cd client
    yarn install
    # or npm install
    cd ..
    ```

## Configuration

### Server Environment Variables

Create a `.env` file in the `server` directory with the following variables:

```
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
PAYPAL_CLIENT_ID=your_paypal_client_id
PAYPAL_CLIENT_SECRET=your_paypal_client_secret
```

*   `MONGO_URI`: Your MongoDB connection string (e.g., `mongodb://localhost:27017/ecommerce` or your MongoDB Atlas URI).
*   `JWT_SECRET`: A strong, random string for JWT token signing.
*   `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`: Your credentials from your Cloudinary dashboard.
*   `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`: Your API credentials from your PayPal Developer account.

## Running the Project

From the root directory of the project, you can start both the client and server concurrently:

```bash
yarn dev
# or npm run dev
```

This command will:
*   Start the backend server using `nodemon` (for automatic restarts on code changes).
*   Start the frontend development server using `vite`.

The application will typically be accessible at:
*   **Frontend**: `http://localhost:5173` (or another port if 5173 is in use)
*   **Backend API**: `http://localhost:8080` (or another port if 8080 is in use)

You can also run the client and server separately:

**To run the server only:**
```bash
cd server
yarn start
# or npm start
```

**To run the client only:**
```bash
cd client
yarn dev
# or npm run dev
