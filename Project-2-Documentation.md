
This project is an online store where customers can browse products, manage a shopping cart, and place orders. The frontend is built with React, the backend uses Express and Node.js to provide a REST API, and MongoDB stores product, user, and order data.
These are the Main API routes

GET /api/products
GET /api/products/:id

POST /api/accounts
POST /api/login
POST /api/logout
GET /api/account
PUT /api/account

GET /api/cart
POST /api/cart
PUT /api/cart/:itemId
DELETE /api/cart/:itemId

POST /api/orders
GET /api/orders
GET /api/orders/:id


To run locally Install dependencies in the frontend and backend directories
Configure the backend environment variables, including the MongoDB connection string
Start the backend then Start the React frontend in a separate terminal.