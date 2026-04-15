#  Book My Ticket – Backend (Hackathon Submission)

##  Overview

This project is a simplified **movie seat booking system** built by extending an existing codebase.
It introduces **authentication, protected booking, and concurrency-safe seat allocation**.

The goal was to simulate a real-world backend scenario where we enhance an existing system instead of building from scratch.

---

##  Features

* 1 User Registration & Login (JWT-based authentication)
* 2 Protected booking endpoints (only logged-in users can book)
* 3 Seat booking system
* 4 Concurrency-safe booking using transactions and row locking (`FOR UPDATE`)
* 5 Prevent duplicate bookings
* 6 Booking associated with authenticated user (`user_id`)
* 7 Public endpoint to view all seats

---

##  Tech Stack

* **Node.js**
* **Express.js**
* **PostgreSQL**
* **Docker**
* **JWT (jsonwebtoken)**
* **bcrypt**

---

##  Setup Instructions

### 1️ Clone the repository

```bash
git clone <your-repo-url>
cd book-my-ticket
```

---

### 2️ Start PostgreSQL (Docker)

```bash
docker start chai-pg
```

Verify:

```bash
docker ps
```

---

### 3️ Install dependencies

```bash
npm install
```

---

### 4️ Start server

```bash
npm start
```

Server will run on:

```
http://localhost:8080
```

---

##  Database Setup

Run inside PostgreSQL:

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255),
  email VARCHAR(255) UNIQUE,
  password VARCHAR(255)
);

ALTER TABLE seats ADD COLUMN user_id INT;
```

---

##  Authentication Flow

1. User registers
2. User logs in → receives JWT token
3. Token is sent in headers for protected routes

Header format:

```
Authorization: Bearer <token>
```

---

##  API Endpoints

---

###  Register User

```
POST /auth/register
```

**Body:**

```json
{
  "name": "john",
  "email": "john@gmail.com",
  "password": "123456"
}
```

---

###  Login User

```
POST /auth/login
```

**Response:**

```json
{
  "token": "JWT_TOKEN"
}
```

---

###  Get Current User

```
GET /me
```

**Headers:**

```
Authorization: Bearer <token>
```

---

###  Get All Seats (Public)

```
GET /seats
```

---

###  Book Seat (Protected)

```
PUT /book/:id
```

**Headers:**

```
Authorization: Bearer <token>
```

---

## How Booking Works

1. A transaction is started (`BEGIN`)
2. The seat row is locked using:

   ```sql
   FOR UPDATE
   ```
3. Seat availability is checked
4. If available:

   * Seat is marked booked
   * User name and `user_id` are stored
5. Transaction is committed (`COMMIT`)

---

## Duplicate Booking Prevention

* If a seat is already booked:

```json
{
  "error": "Seat already booked"
}
```

* Ensured using:

  * Row-level locking (`FOR UPDATE`)
  * Transaction control

---

## Testing Flow

1. Register a user
2. Login → copy token
3. Fetch seats
4. Try booking:

   * Without token → fails
   * With token → succeeds
5. Verify booking in database

---

## Hackathon Requirements Covered

* ✅ Extended existing codebase
* ✅ Implemented authentication
* ✅ Protected booking endpoints
* ✅ Prevented duplicate bookings
* ✅ Associated bookings with users
* ✅ Maintained clean and readable code

---

## Conclusion

This project demonstrates:

* Backend fundamentals
* Secure API design
* Real-world concurrency handling
* Ability to extend an existing production-like system

---

Built as part of a hackathon assignment.
