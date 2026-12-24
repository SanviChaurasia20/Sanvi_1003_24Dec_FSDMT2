
# Inventory Management API

## Project Overview
A REST API built using Node.js, Express.js, MongoDB and Mongoose to manage inventory products.

## Technologies Used
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- Postman

## Database
Database Name: inventoryDB

Collection Name: products

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/products | Add product |
| GET | /api/products | Get all products |
| PUT | /api/products/:id | Update product |
| DELETE | /api/products/:id | Delete product |

## Run Project

1. Install dependencies:
   npm install

2. Create a .env file with:
   MONGO_URI=your_mongodb_connection_string
   PORT=5000

3. Start server:
   node server.js

## Testing
All API endpoints tested using Postman.
