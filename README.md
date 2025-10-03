🛒 Product CRUD System
📘 Overview

This project is a Product Management System built with Node.js, Express.js, and MongoDB (Mongoose).
It provides full CRUD operations with validation and error handling for managing products.

Each product has the following properties:

name (String, required)

price (Number, required, must be >= 0)

category (String, required)

⚙️ Features

✅ Add a new product
✅ Retrieve all products
✅ Retrieve a product by ID
✅ Update a product by ID
✅ Delete a product by ID

💾 Installation & Run
1. Clone the repository
git clone https://github.com/your-username/product-crud-system.git
cd product-crud-system

2. Install dependencies
npm install express mongoose body-parser nodemon

3. Set up MongoDB connection

Make sure MongoDB is installed and running locally, or use MongoDB Atlas.

Update your app.js / server.js file with your MongoDB connection string.

Example:

mongoose.connect("mongodb://127.0.0.1:27017/productDB", {
  useNewUrlParser: true,
  useUnifiedTopology: true
});

4. Run the server
npx nodemon server.js


Server will start on:

http://localhost:3000

📌 API Endpoints
➕ Create a Product

POST /products

{
  "name": "Laptop",
  "price": 55000,
  "category": "Electronics"
}

📖 Get All Products

GET /products

🔍 Get Product by ID

GET /products/:id

✏️ Update Product by ID

PUT /products/:id

{
  "name": "Gaming Laptop",
  "price": 70000,
  "category": "Electronics"
}

❌ Delete Product by ID

DELETE /products/:id

🛠️ Tech Stack

Backend: Node.js, Express.js

Database: MongoDB, Mongoose

Tools: Nodemon, Body-Parser

📜 License

This project is licensed under the MIT License.
