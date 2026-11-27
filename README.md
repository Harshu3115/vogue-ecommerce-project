
# 🛍️ VogueHub - E-Commerce Web Application

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.4-brightgreen)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.1-green)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-purple)
![Maven](https://img.shields.io/badge/Maven-Build-red)

## 📌 Project Overview

VogueHub is a full-stack fashion e-commerce web application developed using Java, Spring Boot, Thymeleaf, Bootstrap, and MySQL.

The application allows customers to browse products, manage shopping carts, add products to their wishlist, apply discount coupons, place orders, and view their order history.

It also provides seller registration, email notifications, and an admin dashboard prototype.

The project follows the MVC architecture and demonstrates backend development, database integration, server-side rendering, password encryption, and session management.

---

## ✨ Key Features

### 👤 Customer Module

- User registration and login
- Secure password hashing using BCrypt
- Session-based authentication
- Customer profile management
- Product browsing
- Product details page
- Customer order history
- Contact and enquiry form

### 🛒 Shopping Cart

- Add products to cart
- Remove products from cart
- Increase and decrease product quantity
- Automatic price calculation
- Discount coupon functionality
- Clear shopping cart
- Final order amount calculation

### ❤️ Wishlist

- Add products to wishlist
- View saved products
- Remove products from wishlist
- Move products from wishlist to cart

### 💳 Checkout and Orders

- Checkout page
- Order placement
- Order confirmation
- Transaction ID generation
- Order history
- Multiple payment method options:
  - Cash on Delivery
  - UPI
  - Credit/Debit Card
  - Net Banking

> Online payment processing is currently simulated.

### 🏪 Seller Module

- Seller registration
- Seller login
- Store information management during registration
- Bank account details collection
- Admin dashboard prototype

### 📧 Email Notifications

- Customer welcome email
- New customer registration notification
- HTML-based email templates
- Gmail SMTP integration
- Spring Boot Mail integration

### 🎟️ Discount Coupon

| Coupon Code | Discount |
|-------------|----------|
| VOGUE10 | 10% OFF |

---

## 🛠️ Technology Stack

### Backend

- Java 17
- Spring Boot 4.0.4
- Spring MVC
- Spring Data JPA
- Hibernate
- Spring Security Crypto
- BCrypt Password Encoder
- Spring Boot Mail

### Frontend

- HTML5
- CSS3
- JavaScript
- Bootstrap 5
- Bootstrap Icons
- Thymeleaf

### Database

- MySQL
- MySQL Connector/J

### Development Tools

- Eclipse IDE
- Maven
- Lombok
- Git
- GitHub
- Spring Boot DevTools
- Apache Tomcat

---

## 🏗️ System Architecture

The application follows a layered MVC architecture.

```mermaid
flowchart TD
    A[Customer / Seller] --> B[Web Browser]
    B --> C[Spring MVC Controller]
    C --> D[Service Layer]
    D --> E[Repository Layer]
    E --> F[(MySQL Database)]
    C --> G[Thymeleaf Templates]
    G --> B
    D --> H[Email Service]
    H --> I[Gmail SMTP]
    C --> J[HTTP Session]
```

---

## 📂 Project Structure

```text
VogueHub/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/VogueHub/VogueHub/
│   │   │       ├── Controller/
│   │   │       ├── Entity/
│   │   │       ├── Repository/
│   │   │       ├── Service/
│   │   │       └── VogueHubApplication.java
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       ├── templates/
│   │       └── application.properties
│   │
│   └── test/
│
├── .mvn/
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

---

## 🗄️ Database Entities

| Entity | Description |
|--------|-------------|
| User | Stores customer account information |
| Product | Stores product information |
| Seller | Stores seller and store details |
| Order | Stores customer order summaries |
| Contact | Stores customer enquiries |

Shopping cart and wishlist information is managed using HTTP sessions.

---

## 🚀 Installation and Setup

### Prerequisites

Make sure the following software is installed:

- Java JDK 17 or 21
- MySQL Server
- Git
- Eclipse IDE or IntelliJ IDEA
- Maven or Maven Wrapper

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

Open the cloned project directory containing the `pom.xml` file.

### Step 2: Create MySQL Database

```sql
CREATE DATABASE IF NOT EXISTS voguehub;
```

### Step 3: Configure Database

Open:

```text
src/main/resources/application.properties
```

Configure the application using environment variables:

```properties
spring.application.name=VogueHub

spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/voguehub}
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD}

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8080

spring.thymeleaf.cache=false
```

### Step 4: Configure Email Service

```properties
spring.mail.host=smtp.gmail.com
spring.mail.port=587

spring.mail.username=${EMAIL_USER:}
spring.mail.password=${EMAIL_PASS:}

spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

Set the following environment variables:

| Variable | Description |
|----------|-------------|
| DB_PASSWORD | MySQL database password |
| DB_USERNAME | MySQL username |
| EMAIL_USER | Gmail address |
| EMAIL_PASS | Gmail App Password |

Never upload actual database credentials or email passwords to GitHub.

### Step 5: Build the Project

For Windows:

```bash
mvnw.cmd clean compile
```

For Linux or macOS:

```bash
./mvnw clean compile
```

### Step 6: Run the Application

For Windows:

```bash
mvnw.cmd spring-boot:run
```

For Linux or macOS:

```bash
./mvnw spring-boot:run
```

Alternatively, run `VogueHubApplication.java` from Eclipse IDE.

### Step 7: Open the Application

```text
http://localhost:8080/home
```

---

## 🔗 Application Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /home | Home page |
| GET | / | Login page |
| POST | /login | Customer login |
| GET/POST | /register | Customer registration |
| GET | /product/{id} | Product details |
| POST | /cart/add | Add product to cart |
| GET | /cart/view | View shopping cart |
| GET | /cart/update/{id} | Update quantity |
| GET | /cart/remove/{id} | Remove product |
| GET | /cart/clear | Clear shopping cart |
| GET | /cart/apply | Apply discount coupon |
| POST | /addToWishlist | Add to wishlist |
| GET | /watchlist | View wishlist |
| GET | /checkout | Checkout page |
| POST | /placeOrder | Place order |
| GET | /orders | Order history |
| GET | /profile | Customer profile |
| GET/POST | /seller/register | Seller registration |
| GET/POST | /seller/login | Seller login |
| GET | /admin/adminDashboard | Admin dashboard |
| GET | /contact | Contact page |
| POST | /submit-contact | Submit enquiry |

---

## 🔄 Application Workflow

```mermaid
flowchart TD
    A[Customer Registration / Login]
    A --> B[Browse Products]
    B --> C[View Product Details]
    C --> D[Add to Cart]
    C --> E[Add to Wishlist]
    E --> D
    D --> F[Apply Discount Coupon]
    F --> G[Checkout]
    G --> H[Select Payment Method]
    H --> I[Place Order]
    I --> J[Order Confirmation]
    J --> K[Order History]
```

---

## 🔐 Security Features

- BCrypt password hashing for customers
- Session-based customer authentication
- JPA repository-based database operations
- Environment variable-based credential configuration recommended

The project is currently intended for development and demonstration purposes. Additional authorization and security improvements are required before production deployment.

---


## 📸 Application Screenshots

### 1. 🔐 Login Page

Customer login interface with email and password authentication, password visibility toggle, forgot password, and account registration options.

![Login Page]<img width="1917" height="976" alt="Screenshot 2026-11-27 165456" src="https://github.com/user-attachments/assets/57213d57-45b6-4da8-8d74-b6c4c9e9a66f" />


---

### 2. 🏠 Home Page

Modern fashion e-commerce homepage featuring product collections, trending products, new arrivals, and shopping navigation.

![Home Page]<img width="1897" height="877" alt="Screenshot 2026-11-27 165514" src="https://github.com/user-attachments/assets/c780c60a-3067-456f-aff0-1d3fcb555a0a" />


---

### 3. ❤️ Watchlist Page

Customers can view their saved products and manage their favourite fashion collections.

![Watchlist Page]<img width="1900" height="972" alt="Screenshot 2026-11-27 165527" src="https://github.com/user-attachments/assets/f788aa75-714c-46a0-9099-67f47de8ac88" />


---

### 4. 🛒 Shopping Cart Page

Shopping cart interface with product quantity management, price calculation, discount coupons, order summary, and checkout options.

![Cart Page]<img width="1912" height="960" alt="Screenshot 2026-11-27 165548" src="https://github.com/user-attachments/assets/37c04e4c-2b63-436f-97c0-b7eaae6fc94e" />


---

### 5. 📦 My Orders Page

Customer order history displaying order numbers, order dates, transaction IDs, payment methods, order status, and total amounts.

![Order Page]<img width="1917" height="926" alt="Screenshot 2026-11-27 165605" src="https://github.com/user-attachments/assets/4142813a-52bc-43f1-a14b-caaf72533cc8" />


---

### 6. 👤 Profile Page

Customer profile dashboard displaying account information, membership date, total orders, total spending, wishlist count, and account settings.

![Profile Page]<img width="1917" height="1035" alt="Screenshot 2026-11-27 165636" src="https://github.com/user-attachments/assets/16afb4d9-6438-42ac-b5ef-d6b1087c8c3c" />


---

-->

---

## 🔮 Future Enhancements

- [ ] Real payment gateway integration
- [ ] Complete Spring Security integration
- [ ] Role-based access control
- [ ] Secure seller password hashing
- [ ] Secure password reset using verification tokens
- [ ] Product inventory management
- [ ] Persistent order line items
- [ ] Product reviews and ratings
- [ ] Order tracking system
- [ ] Automatic order confirmation emails
- [ ] Advanced admin dashboard
- [ ] Sales analytics and reports
- [ ] CSRF protection
- [ ] Docker integration
- [ ] Cloud deployment
- [ ] Automated unit and integration testing

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch to GitHub.
5. Create a Pull Request.

---

## ⭐ Support

If you find this project useful:

- Give this repository a star.
- Fork the repository.
- Share it with other developers.
- Suggest new features and improvements.

---

## 📄 License

A project license has not yet been specified.

---

<div align="center">

### 🛍️ VogueHub - Your Fashion, Your Style

**Built with Java, Spring Boot, Thymeleaf and MySQL**

⭐ Star this repository if you like the project!

</div>
