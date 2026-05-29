# 🛋️ Roaya Furniture E-Commerce Backend

A complete and scalable Furniture E-Commerce Backend System built using **ASP.NET Core Web API** following **Clean Architecture principles**, **Repository Pattern**, and **Service-Based Architecture**.

This project was developed for a client to simulate a real-world production-ready E-Commerce platform with Admin & Customer modules, financial analytics, dynamic pricing, and reporting systems.

---

# 🚀 Features

## Authentication & Security

* JWT Authentication
* Role-Based Authorization (Admin / Customer)
* Secure Password Hashing
* Protected Endpoints
* User Profile Management

---

## Customer Features

* Browse Products
* Product Details
* Category Filtering
* Shopping Cart Management
* Checkout System
* Order History
* Product Reviews & Ratings
* Dynamic Discounted Products

---

## Admin Features

* Dashboard Analytics
* Revenue Tracking
* Product Management
* Category Management
* User Management
* Order Management
* Discount Management
* Review Moderation
* Financial Records
* PDF Report Export

---

## Reporting System

* Arabic PDF Reports
* Dashboard Statistics Export
* Revenue Reports
* Custom Branding Colors

---

# 📊 Project Scale

* 53+ RESTful API Endpoints
* Admin Module
* Customer Module
* Financial Module
* Payment Module
* Reporting Module
* Authentication Module

---

# 🏗 Architecture

The project follows:

* Clean Architecture
* Repository Pattern
* Service Layer Pattern
* DTO Pattern
* Dependency Injection
* Separation of Concerns

# 🛠 Tech Stack

Backend:

* ASP.NET Core Web API
* C#
* Entity Framework Core
* SQL Server
* LINQ

Authentication:

* JWT Authentication
* ASP.NET Identity Password Hasher

Libraries:

* Mapster
* QuestPDF

Patterns:

* Repository Pattern
* Clean Architecture
* Dependency Injection

---

# 📦 Main Modules

## Products

* Create Product
* Update Product
* Delete Product
* Product Images
* Discounts
* Stock Management

## Orders

* Checkout Flow
* Order Tracking
* Order History
* Order Status Management

## Cart

* Add Items
* Remove Items
* Update Quantity
* Clear Cart

## Payments

* Payment History
* Payment Confirmation
* Payment Processing

## Reviews

* Add Review
* Delete Review
* Verified Purchase Reviews

---

# 📄 PDF Reporting

The system supports exporting professional Arabic PDF reports using:

* QuestPDF
* RTL Layout
* Custom Branding
* Financial Statistics
* Revenue Reports

---

# ⚙️ Installation

Clone repository:

```bash
git clone <repo-url>
```

Move into project:

```bash
cd Furniture_E_Commerce
```

Restore packages:

```bash
dotnet restore
```

Update database:

```bash
dotnet ef database update
```

Run project:

```bash
dotnet run
```

---

# 🔑 Environment Variables

Configure:

```json
{
 "Jwt": {
   "Key": "YOUR_SECRET_KEY",
   "Issuer": "YOUR_ISSUER",
   "Audience": "YOUR_AUDIENCE"
 }
}
```

---

# 📈 Future Improvements

* Refresh Tokens
* Redis Caching
* Docker Support
* CI/CD Pipeline
* Unit Testing
* Elasticsearch
* Background Jobs
* Real Payment Gateway Integration

---

# 👨‍💻 Author

Mahmoud Sayed Mohamed [PROF]

Backend Developer | ASP.NET Core Developer

---

## ⭐ If you found this project useful, consider giving it a star.
