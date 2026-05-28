# UPI Without Internet — Offline Mesh Payment System

## Overview

UPI Without Internet is a Spring Boot based backend project that simulates offline UPI payments using a mesh-network inspired communication system.

The project demonstrates how encrypted payment packets can travel across nearby offline devices and later get settled once an internet-enabled bridge device receives the packet.

This project showcases concepts related to:

* Offline-first systems
* Distributed systems
* Secure payment packet handling
* REST API development
* Persistent transaction storage

---

# Features

* Offline payment packet generation
* Mesh packet propagation simulation
* Hybrid encryption using RSA + AES
* SHA-256 PIN hashing
* Idempotent transaction settlement
* Duplicate transaction prevention
* MySQL database integration
* Swagger/OpenAPI documentation
* Persistent transaction history

---

# Tech Stack

## Backend

* Java 22
* Spring Boot 3
* Spring Data JPA
* Hibernate

## Database

* MySQL 8

## API Documentation

* Swagger / OpenAPI

## Security

* RSA-2048
* AES-256-GCM
* SHA-256

---

# System Workflow

1. Sender creates a payment instruction
2. Payment payload is encrypted
3. Packet is injected into the offline mesh
4. Nearby devices propagate the packet
5. Bridge node receives packet
6. Backend validates packet integrity and uniqueness
7. Transaction gets settled in database
8. Duplicate packets are automatically rejected

---

# Database Tables

## accounts

Stores:

* VPA
* Holder name
* Balance
* Version

## transactions

Stores:

* Sender VPA
* Receiver VPA
* Amount
* Packet hash
* Settlement status
* Timestamp

---

# Demo Users

| Name         | VPA       | Balance |
| ------------ | --------- | ------- |
| Rahul Sharma | rahul@upi | ₹5000   |
| Priya Verma  | priya@upi | ₹1000   |
| Amit Singh   | amit@upi  | ₹2500   |
| Neha Gupta   | neha@upi  | ₹500    |

---

# API Endpoints

## Accounts

```http
GET /api/accounts
```

## Transactions

```http
GET /api/transactions
```

## Public Key

```http
GET /api/crypto/public-key
```

## Mesh Status

```http
GET /api/mesh/status
```

## Flush Mesh Queue

```http
POST /api/mesh/flush
```

---

# Swagger UI

Open in browser:

```txt
http://localhost:8080/swagger-ui/index.html
```

---

# How To Run

## Clone Repository

```bash
git clone https://github.com/perryvegehan/UPI_Without_Internet.git
cd UPI_Without_Internet
```

---

## Configure MySQL

Create database:

```sql
CREATE DATABASE upimesh;
```

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/upimesh
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

---

## Run Application

```bash
mvn spring-boot:run
```

---

# Key Concepts Demonstrated

* Distributed systems basics
* Mesh networking simulation
* Hybrid cryptography
* REST API development
* MySQL integration
* Concurrent transaction handling
* Secure packet processing

---

# Future Improvements

* React frontend
* JWT authentication
* Docker support
* QR-based payments
* Redis caching
* Real Bluetooth communication layer
* Kafka event streaming
