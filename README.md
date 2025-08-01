# 🛒 E-Commerce Backend – Mongoose Schema Modeling

This project is part of my backend learning journey, focused on building and understanding data models for a basic e-commerce system using **MongoDB** and **Mongoose**.

---

## 📁 Schemas Included

### ✅ `User` Schema

- Fields: name, email, password, role (optional)
- Can be extended for authentication and order history

### ✅ `Product` Schema

- Fields: name, description, price, category, stock, rating
- Supports future features like images, reviews, and discounts

### ✅ `Category` Schema

- Fields: name, description
- Used to group products into logical categories

### ✅ `Order` Schema

- Fields: orderPrice, address, status (pending, cancelled, delivered)
- Includes nested `orderItems` array using `orderItemSchema`
- References user (`customer`) and each ordered product via `ObjectId`

---

## 🧠 Key Concepts Practiced

- Sub-document schema for `orderItems` inside `orderSchema`
- Reference between collections using `Schema.Types.ObjectId`
- Enum and default values (e.g., status field in orders)
- Required field validations for clean and structured data

---

## 💡 What I Learned

- How to model e-commerce entities in a real-world structure
- Handling one-to-many relationships (user to orders, orders to products)
- Combining embedded documents with referenced documents in Mongoose
- Writing modular, scalable schema files in a Node.js project

---

## 🚀 Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JavaScript

---

## 📦 Folder Structure Example

models/
ecommerce/
user.models.js
product.models.js
category.models.js
order.models.js

yaml
Copy
Edit

---

## 🧑‍💻 Author

**Rohan Kumar Mahto**  
📧 rohankumar993985@gmail.com  
🌐 https://rohan-portfolio-eta.vercel.app  
🔗 https://www.linkedin.com/in/rohan-mahto-5521aa253/  
💻 https://github.com/Rohan04022003
