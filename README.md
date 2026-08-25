# 🦷 BrightSmile — Backend

A RESTful backend API for **BrightSmile Dental Clinic**, a full-stack dental clinic management platform built with Spring Boot.

The system provides secure authentication, appointment management, availability scheduling, clinical records, dental service management, PDF generation, and an AI-powered chatbot integration using OpenAI.

## 🏗️ Architecture

BrightSmile follows a layered backend architecture designed to separate responsibilities and facilitate maintenance and scalability.

```text
┌─────────────────────────────┐
│     Angular Frontend        │
│   BrightSmile Frontend      │
└──────────────┬──────────────┘
               │
               │ REST API / WebSocket
               ▼
┌─────────────────────────────┐
│       Spring Boot API       │
├─────────────────────────────┤
│ Controllers                 │
│ Services                    │
│ Repositories                │
│ Security / JWT              │
└──────────────┬──────────────┘
               │
        ┌──────┴───────┐
        ▼              ▼
┌──────────────┐ ┌──────────────┐
│ PostgreSQL   │ │ OpenAI API   │
│   Database   │ │ AI Chatbot   │
└──────────────┘ └──────────────┘
```

## 🚀 Tech Stack

* **Java 21**
* **Spring Boot 3.5**
* **Spring Security**
* **JWT Authentication**
* **Spring Data JPA**
* **Hibernate**
* **PostgreSQL**
* **Maven**
* **Swagger / OpenAPI**
* **WebSocket**
* **OpenAI API**
* **Lombok**

## ✨ Features

### 🔐 Authentication & Authorization

* User authentication using JWT.
* Secure password-based login.
* Token validation through Spring Security.
* Protected REST endpoints.
* Role-based authorization.
* JWT expiration validation.
* Authentication filters for incoming requests.

  ## 🔐 Default Credentials

| Username | Password | Role |
|----------|----------|------|
| `admin` | `admin123` | `ADMIN` |
| `recepcionista` | `recepcionista123` | `RECEPCIONISTA` |
| `dentista` | `dentista123` | `DENTISTA` |

### 📅 Appointment Management

* Create new appointments.
* Retrieve appointments.
* Search appointments by date.
* Search appointments by identification number.
* Update appointment status.
* Complete past appointments automatically.
* Delete appointments when authorized.
* Appointment status management.

### 🕐 Availability & Scheduling

* Management of available appointment schedules.
* Retrieve available time slots.
* Validation of appointment availability.
* Integration between available schedules and appointment creation.

### 🦷 Clinical Records

* Patient clinical record management.
* Creation and retrieval of clinical histories.
* Update of clinical information.
* Patient-related clinical data management.
* PDF generation for clinical records.

### 🧾 Dental Services

The system manages the dental services offered by the clinic, allowing the frontend to retrieve and display available services when scheduling an appointment.

Examples may include:

* Dental evaluation
* Dental cleaning
* Other clinic services configured in the database

### 🤖 AI-Powered Chatbot

BrightSmile integrates the **OpenAI API** to provide an AI assistant for the dental clinic.

The chatbot can assist users with:

* General information about the clinic.
* Questions about available services.
* Appointment-related information.
* Conversational assistance for patients.
* Chat history management.

The OpenAI API key is managed through environment configuration and is **not committed to the repository**.

### 💬 WebSocket Communication

WebSocket support is included for real-time communication between the backend and frontend, particularly for the chatbot functionality.

### 📄 PDF Generation

The backend includes PDF generation functionality for clinical records, allowing patient information to be generated as downloadable documents.

### 🛡️ Global Exception Handling

A centralized exception handler provides consistent API error responses and helps prevent implementation details from being exposed to clients.

## 📡 API Documentation

The project includes **Swagger / OpenAPI** documentation.

Once the application is running locally, Swagger UI is available at:

```text
http://localhost:8080/swagger-ui/index.html
```

Protected endpoints require JWT authentication.

The general authentication flow is:

```text
1. Login
   ↓
2. Receive JWT
   ↓
3. Include JWT in Authorization header
   ↓
4. Access protected endpoints
```

Example:

```http
Authorization: Bearer your_jwt_token
```

## 📋 Main API Endpoints

### Authentication

```text
POST /auth/login
```

Authenticates a user and returns a JWT token.

### Appointments

```text
GET    /citas
POST   /citas
GET    /citas/fecha/{fecha}
GET    /citas/documento/{documento}
PUT    /citas/{id}/estado
PUT    /citas/completar-pasadas
DELETE /citas/{id}
```

### Availability

```text
GET    /horarios
POST   /horarios
PUT    /horarios/{id}
DELETE /horarios/{id}
```

### Clinical Records

```text
GET    /historias-clinicas
POST   /historias-clinicas
PUT    /historias-clinicas/{id}
```

### Dental Services

```text
GET    /servicios
POST   /servicios
PUT    /servicios/{id}
DELETE /servicios/{id}
```

### Chatbot

```text
POST   /chat
GET    /chat/history
```

> **Note:** The exact available endpoints and authorization requirements are documented through Swagger/OpenAPI.

## 🔐 Security

BrightSmile uses **Spring Security + JWT** to protect the API.

The authentication architecture includes:

```text
Client
  │
  ▼
Login Request
  │
  ▼
AuthController
  │
  ▼
Authentication
  │
  ▼
JWT Token
  │
  ▼
JwtFilter
  │
  ▼
Spring Security
  │
  ▼
Protected Endpoint
```

Sensitive configuration is handled through environment variables and is not stored as plaintext credentials in the repository.

## 🗄️ Database

BrightSmile uses **PostgreSQL** as its relational database.

The backend uses:

* Spring Data JPA
* Hibernate
* Repository pattern
* Entity relationships
* PostgreSQL persistence

Main domain entities include:

```text
User / Authentication
       │
       ├── Appointments
       │       │
       │       ├── Dental Service
       │       └── Available Schedule
       │
       └── Clinical Records

Chat Messages
       │
       └── Chat History
```

## ⚙️ Setup & Installation

### Prerequisites

Make sure the following tools are installed:

* Java 21
* PostgreSQL
* Maven
* Git

### 1. Clone the repository

```bash
git clone https://github.com/ederj08/BrightSmile-Backend.git
cd BrightSmile-Backend
```

### 2. Create the PostgreSQL database

Create a PostgreSQL database for BrightSmile.

For example:

```sql
CREATE DATABASE brightsmile;
```

### 3. Configure environment variables

The application uses environment variables for sensitive configuration.

Configure the required variables in your local environment:

```text
DB_USERNAME=your_database_username
DB_PASSWORD=your_database_password
OPENAI_API_KEY=your_openai_api_key
```

Do **not** commit real credentials or API keys to GitHub.

The repository contains only the required configuration structure/placeholders.

### 4. Run the application

Using Maven:

```bash
mvn spring-boot:run
```

Or using the Maven wrapper:

**Windows:**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
./mvnw spring-boot:run
```

The API will be available at:

```text
http://localhost:8080
```

Swagger documentation:

```text
http://localhost:8080/swagger-ui/index.html
```

## 🌐 Frontend Repository

The Angular frontend for BrightSmile is available here:

[BrightSmile Frontend](https://github.com/ederj08/BrightSmile-Frontend)

## 🔗 Project

**BrightSmile Dental Clinic**

BrightSmile is designed as a complete digital solution for a dental clinic, combining appointment scheduling, patient management, clinical records, authentication, and AI-assisted communication in a modern full-stack application.

## 👨‍💻 Author

**Eder Acuña**

Telecommunications Engineer | Junior Full-Stack Developer

**Technologies:** Java • Spring Boot • Angular • TypeScript • PostgreSQL

[GitHub](https://github.com/ederj08)

---

Built with ❤️ by **Eder Acuña**
