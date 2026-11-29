
# Amazon Clone — Full-Stack E-Commerce Platform

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb)
![Express.js](https://img.shields.io/badge/Express.js-Framework-black)
![Redux](https://img.shields.io/badge/Redux-State_Management-764ABC)
![Stripe](https://img.shields.io/badge/Stripe-Payments-635BFF)
![License](https://img.shields.io/badge/License-MIT-green)

##  Project Overview

Amazon Clone is a full-stack e-commerce web application based on the MERN stack. The application provides an online shopping experience with product browsing, user authentication, shopping cart management, checkout, payment integration, and an administrative dashboard.

The project demonstrates the integration of frontend development, backend services, database management, RESTful APIs, authentication, and business analytics within a single e-commerce platform.

##  Key Features

### Customer Features

- User registration and login
- Product browsing and categorization
- Product search and filtering
- Price-based product sorting
- Product size and color selection
- Shopping cart management
- Product quantity management
- Checkout functionality
- Stripe payment integration
- Order identification and management
- Persistent shopping cart using Redux Persist

### Admin Dashboard

- Administrator authentication
- Product management
- User management
- Order management
- CRUD operations
- Monthly sales visualization
- Product sales reports
- Recent user activity
- Product image uploads using Firebase


##  Technology Stack

| Category | Technologies |
|----------|-------------|
| Frontend | React.js, JavaScript, HTML, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| State Management | Redux, Redux Persist |
| Authentication | JSON Web Token (JWT) |
| Payment Gateway | Stripe |
| Media Storage | Firebase |
| API Testing | Postman |
| Version Control | Git and GitHub |

##  System Architecture

```mermaid
flowchart TD
    A[Customer] --> B[React Frontend]
    C[Administrator] --> D[Admin Dashboard]
    B --> E[Express REST API]
    D --> E
    E --> F[(MongoDB Database)]
    E --> G[JWT Authentication]
    E --> H[Stripe Payments]
    D --> I[Firebase Storage]
```

The application follows a client-server architecture. The frontend communicates with backend REST APIs, which handle business logic, authentication, and database operations.


## Project Structure

The project consists of three primary modules:

- Client — Customer-facing e-commerce application
- API — Backend services and database operations
- Admin — Administrative dashboard

##  Installation and Setup

### Prerequisites

Make sure the following software and services are available:

- Node.js
- npm
- Git
- MongoDB
- Firebase project
- Stripe test environment

### 1. Clone the Repository

```bash
git clone https://github.com/sardarswati2027-ji/Amazon.git
cd Amazon
cd "Amazon Clone"
```

### 2. Configure Backend Environment Variables

Create a `.env` file inside the backend API directory.

```env
MONGO_URL=your_mongodb_connection_string
SECRET_KEY=your_secret_key
JWT_SECRET=your_jwt_secret
STRIPE_KEY=your_stripe_test_secret_key
```

### 3. Configure Frontend Environment Variables

Create a `.env` file inside the client directory.

```env
REACT_STRIPE_KEY=your_stripe_test_publishable_key
```

### 4. Configure Firebase

Create a Firebase project and configure the application for product image and media uploads.

### 5. Install Dependencies

Navigate to each of the API, Client, and Admin directories and run:

```bash
npm install
```

### 6. Start the Application

Open three separate terminals for the backend, frontend, and admin dashboard.

Run the following command in each respective directory:

```bash
npm start
```

Open the local application URLs displayed in the terminals.

---

##  Security Features

- JWT-based authentication
- Password protection
- Role-based authorization
- Protected administrative operations
- Environment-based credential management
- Payment processing through Stripe

Private credentials and `.env` files must not be committed to GitHub. Use Stripe test mode for development and demonstration.


## Application Workflow

1. A user registers or logs into the application.
2. The user browses available products.
3. Selected products are added to the shopping cart.
4. The user proceeds to checkout.
5. Payment is processed through the payment gateway.
6. Order information is managed by the backend.
7. Administrators manage products, users, orders, and sales reports.



##  Learning Objectives

- Full-stack web application development
- RESTful API design and integration
- NoSQL database management
- User authentication and authorization
- Global application state management
- Payment gateway integration
- Administrative dashboard development
- Data visualization and business analytics

## Future Enhancements

- AI-based product recommendations
- Advanced product search
- Wishlist functionality
- Real-time order tracking
- Product reviews and ratings
- Email notifications
- Improved mobile responsiveness
- Automated testing
- Cloud deployment


##  Project Status

This repository is maintained as an educational and portfolio project.

Local configuration, dependency compatibility, and end-to-end functionality should be verified before deployment.

---

##  Repository Maintainer

**Swati Sardar**

GitHub: [sardarswati2027-ji](https://github.com/sardarswati2027-ji)



⭐ If you find this project useful, consider giving the repository a star.
