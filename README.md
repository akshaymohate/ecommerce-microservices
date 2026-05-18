# 🛒 ECommerce Microservices Platform

A scalable, production-ready eCommerce backend built with Java Spring Boot and Microservices Architecture.

---

## 🏗️ Architecture Overview

This project follows a **Microservices Architecture** with the following independent services:

| Service | Description | Port |
|---|---|---|
| API Gateway | Entry point, routes requests | 8080 |
| User Service | Registration, login, JWT auth | 8081 |
| Product Service | Product catalog management | 8082 |
| Order Service | Order placement and tracking | 8083 |
| Payment Service | Razorpay/Stripe integration | 8084 |
| Notification Service | Email/SMS via Kafka events | 8085 |

---

## 🚀 Tech Stack

- **Language:** Java 17
- **Framework:** Spring Boot 3.x
- **Architecture:** Microservices
- **API:** RESTful APIs
- **Database:** MySQL (per service)
- **Caching:** Redis
- **Messaging:** Apache Kafka
- **Payment:** Razorpay / Stripe
- **Security:** Spring Security + JWT
- **Build Tool:** Maven
- **ORM:** Hibernate / Spring Data JPA

---

## ✨ Key Features

- ✅ User registration and login with JWT authentication
- ✅ Product catalog with search and filtering
- ✅ Cart management and order placement
- ✅ Payment gateway integration (Razorpay/Stripe)
- ✅ Redis caching for improved performance
- ✅ Kafka-based async communication between services
- ✅ RESTful APIs with proper error handling
- ✅ MySQL database per microservice (Database per Service pattern)

---

## 📁 Project Structure

```
ecommerce-microservices/
├── api-gateway/
│   └── src/main/java/...
├── user-service/
│   └── src/main/java/...
├── product-service/
│   └── src/main/java/...
├── order-service/
│   └── src/main/java/...
├── payment-service/
│   └── src/main/java/...
├── notification-service/
│   └── src/main/java/...
└── docker-compose.yml
```

---

## ⚙️ How to Run Locally

### Prerequisites
- Java 17+
- Maven
- MySQL
- Redis
- Apache Kafka

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/mohate-akshay/ecommerce-microservices.git

# 2. Go into any service
cd user-service

# 3. Configure application.properties with your DB credentials

# 4. Build and run
mvn spring-boot:run
```

---

## 🔗 API Endpoints (Sample)

### User Service
| Method | Endpoint | Description |
|---|---|---|
| POST | /api/users/register | Register new user |
| POST | /api/users/login | Login and get JWT |
| GET | /api/users/{id} | Get user profile |

### Product Service
| Method | Endpoint | Description |
|---|---|---|
| GET | /api/products | Get all products |
| GET | /api/products/{id} | Get product by ID |
| POST | /api/products | Add new product |

### Order Service
| Method | Endpoint | Description |
|---|---|---|
| POST | /api/orders | Place an order |
| GET | /api/orders/{id} | Get order details |
| GET | /api/orders/user/{userId} | Get user orders |

---

## 📊 System Design

```
Client Request
     │
     ▼
[API Gateway :8080]
     │
     ├──▶ [User Service] ──▶ MySQL
     ├──▶ [Product Service] ──▶ MySQL + Redis Cache
     ├──▶ [Order Service] ──▶ MySQL
     │         │
     │         ▼
     │    [Kafka Topic: order-placed]
     │         │
     │         ▼
     ├──▶ [Payment Service] ──▶ Razorpay API
     └──▶ [Notification Service] ──▶ Email/SMS
```

---

## 🧠 What I Learned

- Designing loosely coupled microservices
- Implementing async communication with Kafka
- Using Redis for caching frequently accessed data
- Integrating third-party payment gateways
- JWT-based authentication across services
- RESTful API design best practices

---

## 👨‍💻 Author

**Mohate Akshay**
- LinkedIn: [linkedin.com/in/mohate-akshay](https://linkedin.com/in/mohate-akshay)
- Email: mohateakshay9@gmail.com

---

⭐ If you found this project helpful, please give it a star!
