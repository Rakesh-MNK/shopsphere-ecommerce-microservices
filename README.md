# 🛒 ShopSphere: E-Commerce Microservices Platform

> An event-driven **e-commerce backend** built with **Java 17, Spring Boot 3.2 and Spring Cloud 2023.0**. Eight independent services handle authentication, products, orders, inventory, payments and notifications, all reachable through a single API Gateway.

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-brightgreen)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2023.0-green)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-3.x-black)
![MySQL](https://img.shields.io/badge/MySQL-8-blue)
![Maven](https://img.shields.io/badge/Maven-3.9+-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📌 Table of Contents

1. [Project Profile](#-project-profile)
2. [Project Summary](#-project-summary)
3. [Key Features](#-key-features)
4. [Tech Stack](#-tech-stack)
5. [Architecture](#-architecture)
6. [Services Overview](#-services-overview)
7. [Business Flow](#-business-flow)
8. [Prerequisites](#-prerequisites)
9. [How to Download and Run Locally](#-how-to-download-and-run-locally)
10. [Quick Test (5-minute demo)](#-quick-test-5-minute-demo)
11. [API Reference](#-api-reference)
12. [Kafka Events](#-kafka-events)
13. [Security](#-security)
14. [Resilience and Fault Tolerance](#-resilience-and-fault-tolerance)
15. [Testing](#-testing)
16. [Troubleshooting](#-troubleshooting)
17. [Roadmap and Future Improvements](#-roadmap-and-future-improvements)

---

## 👤 Project Profile

| | |
|---|---|
| **Project title** | ShopSphere: Event-Driven E-Commerce Microservices Platform |
| **Type** | Personal portfolio project (backend) |
| **My role** | Backend Developer (sole developer: design, development, testing) |
| **Tech stack** | Java 17, Spring Boot 3.2, Spring Cloud (Gateway, Eureka, OpenFeign), Spring Security + JWT, Apache Kafka, Resilience4J, MySQL 8, Maven, JUnit, Postman |

**Description**

An event-driven e-commerce backend made of 8 Spring Boot microservices behind an API Gateway with Eureka service discovery. It supports JWT role-based security (Customer and Admin), an order, inventory and payment workflow with automatic stock rollback on payment failure, asynchronous Kafka events for notifications and low-stock alerts, and Resilience4J circuit breakers with fallbacks on all inter-service calls. Each service owns its own MySQL database.

**Roles and responsibilities**

- Designed the overall microservices architecture and the service boundaries (one responsibility and one database per service).
- Built the API Gateway and Eureka service discovery setup, with routing by service name (`lb://`).
- Implemented JWT authentication and role-based authorization (`CUSTOMER`, `ADMIN`), validated at the gateway and again inside each service.
- Developed the order workflow: price lookup, stock reservation, payment, confirmation, and cancellation with restocking.
- Implemented compensation logic so stock reserved for a failed order is released automatically.
- Integrated Apache Kafka producers and consumers for product, order, payment and low-stock events.
- Added Resilience4J circuit breakers and fallback factories to all OpenFeign clients, returning a clean `503` on outages.
- Wrote unit tests for each service and an end-to-end Postman collection with automated assertions.
- Wrote the documentation, including architecture diagrams, API reference and setup guide.

---

## 👔 Project Summary

This project is a **backend system that simulates how an online shop works**, in a smaller form than platforms such as Amazon or Flipkart.

Instead of one large application, the system is split into **8 services**: 6 business services (Auth, Product, Order, Inventory, Payment, Notification) plus an API Gateway and a Eureka registry. Each business service has its own database. Services talk to each other with **REST calls (OpenFeign)** and **Kafka messages**.

**What this project demonstrates**

| Skill | Where it is shown |
|---|---|
| Microservices architecture | 8 independent services, each with its own port, and its own database where it stores data |
| Service discovery and API gateway | Eureka + Spring Cloud Gateway |
| Authentication and authorization | JWT login, roles `CUSTOMER` and `ADMIN`, `@PreAuthorize` |
| Event-driven design | Apache Kafka producers and consumers |
| Inter-service communication | OpenFeign clients |
| Fault tolerance | Resilience4J circuit breakers with fallbacks |
| Data consistency | Stock reservation with compensation (rollback) on failure |
| Testing | Unit tests and a Postman collection with assertions |
| Clean code practices | Layered code, DTOs, role-based access, environment-based config |

**In one sentence:** a customer logs in, places an order, stock is reserved, payment is processed, the order is confirmed or failed, and notifications are generated automatically.

---

## ✨ Key Features

- 🔐 **JWT authentication** with two roles: `CUSTOMER` and `ADMIN`
- 📦 **Product management**: admin creates, updates and deletes products; customers browse
- 🧾 **Order management**: create order, cancel order, view own orders
- 🏬 **Inventory management**: reserve, release, confirm, restock, low-stock alerts
- 💳 **Simulated payment gateway** with success and failure scenarios
- 🔔 **Notifications** generated from Kafka events (email is simulated by logging)
- 🚪 **Single entry point** through the API Gateway (`localhost:8080`)
- 🛡️ **Circuit breakers** on every Feign client, so one failing service does not bring down the others
- 🔁 **Compensation logic**: stock reserved for a failed order is released automatically
- 🧪 **Postman collection** that runs the full flow with automated assertions

---

## 🧰 Tech Stack

| Area | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.2 |
| Microservice toolkit | Spring Cloud 2023.0 (Eureka, Gateway, OpenFeign) |
| Messaging | Apache Kafka 3.x (KRaft mode, no ZooKeeper) |
| Database | MySQL 8 (one database per service) |
| Security | Spring Security, JWT (HS256) |
| Resilience | Resilience4J (Circuit Breaker + Fallback) |
| Build tool | Maven 3.9+ |
| API testing | Postman |

---

## 🧱 Architecture

```mermaid
flowchart LR
    Client([Client / Postman]) --> GW[API Gateway :8080<br/>JWT check + routing]

    GW --> AUTH[Auth Service :8081]
    GW --> PROD[Product Service :8082]
    GW --> ORD[Order Service :8083]
    GW --> INV[Inventory Service :8084]
    GW --> PAY[Payment Service :8085]
    GW --> NOTI[Notification Service :8086]

    EUREKA[(Eureka :8761<br/>Service Registry)]
    GW -. registers .-> EUREKA
    AUTH -. registers .-> EUREKA
    PROD -. registers .-> EUREKA
    ORD -. registers .-> EUREKA
    INV -. registers .-> EUREKA
    PAY -. registers .-> EUREKA
    NOTI -. registers .-> EUREKA

    ORD -- Feign --> PROD
    ORD -- Feign --> INV
    ORD -- Feign --> PAY
    PAY -- Feign --> INV

    PROD -- product_event --> KAFKA{{Kafka :9092}}
    ORD -- order_event --> KAFKA
    PAY -- payment_event --> KAFKA
    INV -- low_stock_event --> KAFKA
    KAFKA -- product_event --> INV
    KAFKA -- order / payment / low-stock --> NOTI
```

**Design rules followed**

- Every service is a **separate Maven project** (no parent POM, no multi-module), so each can be built and run independently.
- **Database per service**: no service reads another service's tables.
- Synchronous calls use **Feign**; asynchronous events use **Kafka**.
- The **gateway** is the only public entry point. Services are reached by name (`lb://SERVICE-NAME`) through Eureka.

---

## 🧩 Services Overview

| Service | Port | Database | Responsibility |
|---|---|---|---|
| **EurekaService** | 8761 | none | Service registry and dashboard |
| **APIGatewayService** | 8080 | none | Single entry point, JWT validation, routing (`lb://`) |
| **AuthService** | 8081 | `auth_db` | Register, login, JWT creation, roles `CUSTOMER` and `ADMIN` |
| **ProductService** | 8082 | `product_db` | Admin CRUD, customer read-only, publishes `product_event` |
| **OrderService** | 8083 | `order_db` | Create and cancel orders, calls Product, Inventory and Payment via Feign, publishes `order_event` |
| **InventoryService** | 8084 | `inventory_db` | Consumes `product_event`; reserve, release, confirm and restock stock; publishes `low_stock_event` |
| **PaymentService** | 8085 | `payment_db` | Payment success or failure, calls Inventory via Feign, publishes `payment_event` |
| **NotificationService** | 8086 | `notification_db` | Consumes order, payment and low-stock events and stores notifications |

---

## 🔄 Business Flow

### Order lifecycle (step by step)

1. **Admin creates a product** (with `initialStock`). ProductService saves it and publishes `PRODUCT_CREATED` on `product_event`.
2. **InventoryService** consumes that event and creates the stock row.
3. **Customer creates an order.** OrderService (via Feign):
   - gets the price from ProductService,
   - **reserves** stock in InventoryService (available → reserved),
   - saves the order and publishes `ORDER_CREATED`,
   - calls PaymentService.
4. **PaymentService** processes the payment:
   - ✅ **Success**: Inventory `confirm` (the reserved quantity is permanently deducted)
   - ❌ **Failure**: Inventory `release` (the quantity is added back)
   - saves the payment and publishes `payment_event`.
5. **OrderService** sets the order status to `CONFIRMED` or `PAYMENT_FAILED`, then stores and publishes `order_event`.
6. **Cancel** (only allowed for `CONFIRMED` orders): Inventory `restock`, the order becomes `CANCELLED`, and `ORDER_CANCELLED` is published.
7. **Low-stock alert**: InventoryService publishes `low_stock_event` when available stock is **5 or fewer**.
8. **NotificationService** consumes order, payment and low-stock events and stores notifications (email is simulated by logging).

> Payments are simulated. Cancelling an order restocks inventory but does not trigger a real refund (see the roadmap).

### Sequence diagram (place an order)

```mermaid
sequenceDiagram
    actor C as Customer
    participant GW as API Gateway
    participant O as OrderService
    participant P as ProductService
    participant I as InventoryService
    participant PAY as PaymentService
    participant K as Kafka
    participant N as NotificationService

    C->>GW: POST /api/orders (JWT)
    GW->>O: forward request
    O->>P: get product price (Feign)
    O->>I: reserve stock (Feign)
    O->>O: save order (PENDING)
    O->>K: ORDER_CREATED
    O->>PAY: pay (Feign)
    alt Payment success
        PAY->>I: confirm stock
        PAY->>K: payment_event (SUCCESS)
        O->>O: status = CONFIRMED
    else Payment failed
        PAY->>I: release stock
        PAY->>K: payment_event (FAILED)
        O->>O: status = PAYMENT_FAILED
    end
    O->>K: order_event
    K->>N: store notification
    O-->>C: order response
```

### Order statuses

| Status | Meaning |
|---|---|
| `PENDING` | Order saved, payment not yet completed |
| `CONFIRMED` | Stock reserved and payment succeeded |
| `PAYMENT_FAILED` | Payment was declined and stock was released |
| `CANCELLED` | Customer cancelled a confirmed order and stock was restocked |

---

## ✅ Prerequisites

Install these **before** running the project:

| Tool | Version | Check command |
|---|---|---|
| JDK | 17 or higher | `java -version` |
| Maven | 3.9+ | `mvn -version` |
| MySQL | 8 | `mysql --version` |
| Apache Kafka | 3.x (example uses 3.7.0) | `bin/kafka-topics.sh --version` |
| Git | any | `git --version` |

**MySQL settings**

- Must run on `localhost:3306`.
- Default credentials: user `root`, password `root`.
- To use different credentials, set the environment variables `DB_USER` and `DB_PASSWORD`.
- **You do not need to create databases manually.** They are created automatically.

---

## 🚀 How to Download and Run Locally

### Step 1: Download the project

```bash
git clone https://github.com/Rakesh-MNK/shopsphere-ecommerce-microservices.git
cd shopsphere-ecommerce-microservices
```

Or click **Code → Download ZIP** on GitHub and extract it.

### Step 2: Start MySQL

Make sure the MySQL server is running on port `3306`.

### Step 3: Start Kafka (KRaft mode, no ZooKeeper)

```bash
cd kafka_2.13-3.7.0
KAFKA_CLUSTER_ID=$(bin/kafka-storage.sh random-uuid)
bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c config/kraft/server.properties
bin/kafka-server-start.sh config/kraft/server.properties
```

> **Windows:** use the scripts in `bin\windows\*.bat` and run `bin\windows\kafka-storage.bat random-uuid` to generate the cluster ID.
> Kafka topics are created automatically by the services, so nothing else is needed.

### Step 4: Start the services (one terminal per service)

⚠️ **Order matters.** Start Eureka first and wait until it is fully up.

```bash
cd EurekaService         && mvn spring-boot:run   # 1st, wait until it is up
cd APIGatewayService     && mvn spring-boot:run
cd AuthService           && mvn spring-boot:run
cd ProductService        && mvn spring-boot:run
cd InventoryService      && mvn spring-boot:run
cd PaymentService        && mvn spring-boot:run
cd OrderService          && mvn spring-boot:run
cd NotificationService   && mvn spring-boot:run
```

Run each command from the repository root, in its own terminal.

### Step 5: Verify everything is running

Open the Eureka dashboard at **http://localhost:8761**. All services should be listed as `UP`.

### Default admin account (demo only)

| Email | Password |
|---|---|
| `admin@shop.com` | `Admin@123` |

It is created automatically the first time AuthService starts. Customers register themselves using `/api/auth/register`.

> ⚠️ These credentials and the default `root/root` database login are for local demos only. Change them, and `jwt.secret`, before any real deployment.

---

## ⚡ Quick Test (5-minute demo)

All requests go through the gateway: **`http://localhost:8080`**

### Easiest way: Postman

1. Import `postman/ShopSphere_Microservices_Collection.json`.
2. Open **Runner** and run the collection **in order**.
3. Tokens and IDs are saved automatically in collection variables.
4. The collection includes assertions for role-based access, stock changes, payment failure and cancel flows.

### Manual way: curl

**1. Log in as admin and get a token**

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@shop.com","password":"Admin@123"}'
```

**2. Use the token on protected endpoints**

```bash
curl http://localhost:8080/api/products \
  -H "Authorization: Bearer <YOUR_JWT_TOKEN>"
```

**3. Place an order (as a CUSTOMER)**

```bash
curl -X POST http://localhost:8080/api/orders \
  -H "Authorization: Bearer <CUSTOMER_JWT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
        "items": [ { "productId": 1, "quantity": 2 } ],
        "paymentMethod": "CARD",
        "cardNumber": "4111111111111111"
      }'
```

> For the exact request bodies of register and product creation, see the Postman collection.

### Test payment failure

A card number ending in **`0000`** (or payment method **`FAIL`**) is declined by the simulated gateway. The order becomes `PAYMENT_FAILED` and the stock is released automatically.

```json
{ "items": [ { "productId": 1, "quantity": 1 } ], "paymentMethod": "CARD", "cardNumber": "4111111111110000" }
```

### Screenshots

<!-- Add your screenshots to a docs/images folder, then uncomment these lines -->
<!-- ![Eureka dashboard](docs/images/eureka-dashboard.png) -->
<!-- ![Postman runner results](docs/images/postman-runner.png) -->

---

## 📚 API Reference

Base URL: `http://localhost:8080`

### Auth

| Method | Path | Access |
|---|---|---|
| POST | `/api/auth/register` | Public |
| POST | `/api/auth/login` | Public |
| GET | `/api/auth/me` | Any logged-in user |
| POST | `/api/auth/admin/register` | ADMIN |

### Products

| Method | Path | Access |
|---|---|---|
| POST | `/api/products` | ADMIN |
| PUT | `/api/products/{id}` | ADMIN |
| DELETE | `/api/products/{id}` | ADMIN |
| GET | `/api/products`, `/api/products/{id}` | CUSTOMER, ADMIN |

### Orders

| Method | Path | Access |
|---|---|---|
| POST | `/api/orders` | CUSTOMER |
| PUT | `/api/orders/{id}/cancel` | CUSTOMER (owner only) |
| GET | `/api/orders/my` | Role based |
| GET | `/api/orders/{id}` | Role based |
| GET | `/api/orders` | ADMIN |

### Inventory

| Method | Path | Access |
|---|---|---|
| GET | `/api/inventory/{productId}` | Role based |
| GET | `/api/inventory` | ADMIN |
| POST | `/api/inventory/add-stock` | ADMIN |

### Payments

| Method | Path | Access |
|---|---|---|
| GET | `/api/payments/my` | Authenticated |
| GET | `/api/payments/order/{orderId}` | Authenticated |

### Notifications

| Method | Path | Access |
|---|---|---|
| GET | `/api/notifications/my` | CUSTOMER |
| GET | `/api/notifications` | ADMIN |
| GET | `/api/notifications/admin-alerts` | ADMIN |

### Common HTTP status codes

| Code | Meaning |
|---|---|
| `200` / `201` | Success / created |
| `400` | Validation error or business rule violated |
| `401` | Missing, invalid or expired JWT |
| `403` | Authenticated but the role is not allowed |
| `404` | Resource not found |
| `503` | A dependent service is unavailable (circuit breaker fallback) |

---

## 📨 Kafka Events

| Topic | Produced by | Consumed by | Examples |
|---|---|---|---|
| `product_event` | ProductService | InventoryService | `PRODUCT_CREATED` |
| `order_event` | OrderService | NotificationService | `ORDER_CREATED`, `ORDER_CANCELLED` |
| `payment_event` | PaymentService | NotificationService | payment success / failure |
| `low_stock_event` | InventoryService | NotificationService | stock ≤ 5 |

---

## 🔐 Security

- The **API Gateway validates the JWT** on every request.
- **Each service validates the JWT again** (shared HS256 secret `jwt.secret`), so services stay safe even if they are called directly.
- **Role-based access control** is enforced with `@PreAuthorize` (`CUSTOMER` vs `ADMIN`).
- The caller's token is **forwarded explicitly** on Feign calls between services.
- Customers can only cancel or view **their own** orders.

---

## 🧯 Resilience and Fault Tolerance

- Every Feign client in **OrderService** and **PaymentService** runs inside a **Resilience4J circuit breaker** with a **fallback factory**.
- Business errors (HTTP 4xx) are **passed through** to the caller unchanged.
- Service outages are converted into a clean **HTTP 503** response.
- **Compensation:** if an order fails after stock was reserved, the reserved stock is released automatically, so inventory never stays locked.

---

## 🧪 Testing

Run unit tests inside any service folder:

```bash
cd OrderService
mvn test
```

> Unit tests do **not** need MySQL or Kafka running.

For end-to-end testing, use the Postman collection in `postman/`.

---

## 🩺 Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `Access denied for user 'root'` | Wrong MySQL password | Set `DB_USER` and `DB_PASSWORD` environment variables |
| Services do not appear in Eureka | Eureka started late | Start Eureka first, wait, then start the others |
| `Connection refused localhost:9092` | Kafka not running | Start Kafka (Step 3) |
| `Port already in use` | Another app uses the port | Stop it or free ports 8080-8086 and 8761 |
| `401 Unauthorized` | Missing or expired token | Log in again and send `Authorization: Bearer <token>` |
| `403 Forbidden` | Wrong role | Use an ADMIN token for admin endpoints |
| `503 Service Unavailable` | A dependent service is down | Check the Eureka dashboard and restart the service |
| `java: invalid target release` | Old JDK | Install JDK 17 or higher |

---

## 🔧 Roadmap and Future Improvements

This project is built to be easy to run locally, so production hardening is intentionally left out. Planned improvements:

- [ ] Docker and Docker Compose (one command to start everything)
- [ ] GitHub Actions CI (`mvn verify` for every service)
- [ ] Swagger / OpenAPI documentation
- [ ] Integration tests with Testcontainers (MySQL and Kafka)
- [ ] Outbox pattern and Kafka transactions for guaranteed event delivery
- [ ] Refund flow when a confirmed order is cancelled
- [ ] Secrets from environment variables (`jwt.secret`, database passwords)
- [ ] Centralized configuration, distributed tracing and monitoring (Prometheus, Grafana, Zipkin)
