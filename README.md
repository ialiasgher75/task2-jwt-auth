# Task 2 - JWT Authentication System

A secure authentication system built with Node.js, Express, and MongoDB featuring JWT tokens and bcrypt password hashing.

## Tech Stack
- Node.js
- Express.js
- MongoDB (Mongoose)
- JWT (jsonwebtoken)
- bcryptjs

## Features
- User Registration
- User Login
- Protected Routes
- Password Hashing (bcrypt)
- JWT Token Authentication

## API Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /auth/register | Register a new user | No |
| POST | /auth/login | Login and get token | No |
| GET | /auth/me | Get current user | Yes |

## Setup

1. Clone the repository
   git clone https://github.com/ialiasgher75/task2-jwt-auth.git

2. Install dependencies
   npm install

3. Create .env file
   PORT=5001
   MONGO_URI=your_mongodb_uri
   JWT_SECRET=your_jwt_secret

4. Run the server
   npm run dev

## Testing

### Register
POST /auth/register
{
  "name": "Ali Ahmed",
  "email": "ali@gmail.com",
  "password": "123456",
  "role": "user"
}

### Login
POST /auth/login
{
  "email": "ali@gmail.com",
  "password": "123456"
}

### Protected Route
GET /auth/me
Headers:
  Authorization: Bearer your_token_here
