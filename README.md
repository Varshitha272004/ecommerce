# 🛒 E-Commerce Web Application with Online Payment Integration

A full-stack **E-Commerce Web Application** built using **Python Flask**, **MySQL**, **HTML**, **CSS**, **JavaScript**, and **Bootstrap**. The application provides a complete online shopping experience with secure user authentication, product management, shopping cart, Razorpay payment integration, order tracking, refund management, and an admin dashboard.

---

## 🚀 Features

### 👤 User Features
- User Registration & Login
- Secure Authentication
- Browse Products by Categories
- Product Search & Filtering
- Shopping Cart Management
- Add, Update & Remove Cart Items
- Online Payment using Razorpay
- Order Placement
- Order History
- Delivery Tracking
- Address Management
- Product Reviews & Ratings
- Profile Management
- Password Reset

### 👨‍💼 Admin Features
- Admin Dashboard
- Product Management (Add, Edit, Delete)
- Category Management
- Order Management
- Payment Management
- Delivery Tracking Management
- Customer Management
- Refund Request Management
- Sales & Revenue Overview

---

# 🏗️ System Architecture

```
                 User
                   │
                   ▼
        HTML • CSS • JavaScript
                   │
                   ▼
             Flask Backend
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
     MySQL Database      Razorpay API
```

---

# 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript
- Bootstrap

### Backend
- Python
- Flask

### Database
- MySQL

### Payment Gateway
- Razorpay

### Tools
- Visual Studio Code
- Git & GitHub
- Postman

---

# 📂 Project Structure

```
Ecommerce_Project/
│
├── routes/
├── static/
│   ├── css/
│   ├── js/
│   └── uploads/
│
├── templates/
│   ├── admin/
│   ├── cart/
│   ├── orders/
│   ├── products/
│   ├── profile/
│   └── addresses/
│
├── utils/
├── config.py
├── database.py
├── app.py
├── requirements.txt
└── README.md
```

---

# 💻 Modules

## Authentication
- User Registration
- Login
- Logout
- Password Reset
- Session Management

## Product Module
- Product Listing
- Product Details
- Categories
- Product Images
- Search Products

## Shopping Cart
- Add to Cart
- Update Quantity
- Remove Products

## Order Management
- Place Orders
- View Order History
- Track Delivery Status

## Payment Module
- Razorpay Integration
- Payment Verification
- Payment History

## Refund Module
- Refund Request
- Refund Status

## Admin Panel
- Product Management
- Order Management
- Payment Monitoring
- Customer Management
- Dashboard Analytics

---

# 🗄️ Database Tables

- Users
- Products
- Categories
- Cart
- Cart Items
- Orders
- Order Items
- Payments
- Refunds
- Delivery Tracking
- Addresses
- Feedback
- Product Images

---

# 🔒 Security Features

- Password Hashing
- Session-Based Authentication
- Secure User Login
- SQL Injection Prevention
- Role-Based Access Control

---

# ⚡ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/ecommerce-web-application.git
```

### Navigate to Project

```bash
cd ecommerce-web-application
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Database

- Create a MySQL database.
- Import the SQL file.
- Update database credentials in `config.py`.

Example:

```python
MYSQL_HOST = "localhost"
MYSQL_USER = "root"
MYSQL_PASSWORD = "your_password"
MYSQL_DB = "ecommerce"
```

### Configure Razorpay

Add your Razorpay API keys.

```python
RAZORPAY_KEY_ID = "YOUR_KEY"
RAZORPAY_SECRET = "YOUR_SECRET"
```

### Run Application

```bash
python app.py
```

Open:

```
http://127.0.0.1:5000
```

---

# 📷 Screenshots

Add screenshots of:

- Home Page
- Login Page
- Registration Page
- Product Listing
- Product Details
- Shopping Cart
- Checkout
- Razorpay Payment
- Order Tracking
- Admin Dashboard
- Product Manager Dashboard
- Order Manager Dashboard
- Payment Dashboard

---

# 📈 Future Enhancements

- Mobile Application
- AI-based Product Recommendations
- AI Chatbot
- Voice Search
- Multi-language Support
- Cloud Deployment
- Two-Factor Authentication (2FA)
- Push Notifications
- Advanced Analytics Dashboard

---

# 🤝 Contributors

- Bhavana Shetty
- Lakshmi H K
- Ashik S
- **Varshitha N**

---

# 📜 License

This project is developed for educational and learning purposes.

---

# ⭐ Support

If you like this project, don't forget to ⭐ **Star** this repository.
