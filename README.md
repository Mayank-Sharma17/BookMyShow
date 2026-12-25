# 🎬 BookMyShow Clone

A full-stack movie ticket booking application with a **Spring Boot 4** REST API and a **vanilla JavaScript** frontend. Browse movies, find shows by city and date, pick seats, book tickets and cancel bookings.

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.1-brightgreen)
![MySQL](https://img.shields.io/badge/MySQL-8-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow)

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Database Design](#database-design)
- [Booking Flow](#booking-flow)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)

## Features

- Movie catalog with search and language/genre filters
- Showtimes by city and date
- Seat selection and ticket booking
- Customer profiles (create, log in by email or phone)
- Booking history and cancellation with seat release
- Centralized error handling with a consistent JSON error format
- Optimistic locking on shows to guard against conflicting bookings

## Tech Stack

| Layer    | Technology                                   |
|----------|----------------------------------------------|
| Frontend | HTML5, CSS3, JavaScript (Fetch API)          |
| Backend  | Java 21, Spring Boot 4.1.1, Spring Web MVC   |
| Data     | Spring Data JPA, Hibernate, MySQL            |
| Build    | Maven (wrapper included)                     |

## Architecture

The backend follows a layered design. Controllers handle HTTP, services hold business rules, repositories handle persistence, and DTOs shape the data sent to clients.

```mermaid
flowchart LR
    UI["Frontend<br/>HTML / CSS / JS"] -->|"REST + JSON"| C["Controllers"]
    subgraph API["Spring Boot API :8080"]
        C --> S["Services"]
        S --> R["Repositories"]
        E["ApiExceptionHandler"] -.->|"error responses"| C
    end
    R -->|"JPA / Hibernate"| DB[("MySQL")]
```

## Database Design

```mermaid
erDiagram
    MOVIES ||--o{ SHOWS : "screened as"
    THEATRES ||--o{ SHOWS : hosts
    SHOWS ||--o{ SHOW_SEATS : has
    SHOWS ||--o{ BOOKINGS : receives
    CUSTOMERS ||--o{ BOOKINGS : makes
    BOOKINGS ||--o{ BOOKING_TABLE : contains

    MOVIES {
        bigint id PK
        string title UK
        string language
        string genre
        int duration_minutes
        boolean active
    }
    THEATRES {
        bigint id PK
        string name
        string city
        string address
    }
    SHOWS {
        bigint id PK
        bigint movie_id FK
        bigint theatre_id FK
        datetime starts_at
        datetime ends_at
        decimal ticket_price
        int total_seats
        int available_seats
        bigint version
    }
    SHOW_SEATS {
        bigint id PK
        bigint show_id FK
        string seat_label
        boolean reserved
    }
    CUSTOMERS {
        bigint id PK
        string name
        string email UK
        string phone UK
    }
    BOOKINGS {
        bigint id PK
        bigint show_id FK
        bigint customer_id FK
        decimal total_amount
        string status
        datetime booked_at
    }
    BOOKING_TABLE {
        bigint booking_id FK
        string seat_label
    }
```

## Booking Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Frontend
    participant API as BookingController
    participant Svc as BookingService
    participant DB as MySQL

    User->>UI: Select seats and confirm
    UI->>API: POST /api/v1/bookings/shows/{showId}
    API->>Svc: book(showId, request)
    Svc->>DB: Load show, customer and seats
    alt Seats available
        Svc->>DB: Reserve seats, update count, save booking
        Svc-->>API: BookingResponse
        API-->>UI: 201 Created
    else Seats unavailable
        Svc-->>API: SeatUnavailableException
        API-->>UI: 409 Conflict
    end
```

The booking runs in a single transaction, so it either completes fully or rolls back.

## Project Structure

```text
BookMyShow/
├── BookMyShowBE/
│   ├── src/main/java/com/cfs/BookMyShowBE/
│   │   ├── config/        # CORS configuration
│   │   ├── controller/    # REST endpoints and exception handler
│   │   ├── dto/           # Request and response records
│   │   ├── entity/        # JPA entities
│   │   ├── repository/    # Spring Data repositories
│   │   └── service/       # Business logic and custom exceptions
│   ├── src/main/resources/
│   └── pom.xml
└── BookMyShowFE/
    ├── index.html
    ├── style.css
    └── app.js
```

## Getting Started

### Prerequisites

- JDK 21
- MySQL 8
- Python 3 (or any static file server)

### 1. Clone

```bash
git clone https://github.com/Mayank-Sharma17/BookMyShow.git
cd BookMyShow
```

### 2. Configure the database

Set your own credentials as environment variables. They override `application.properties`.

```bash
# macOS / Linux
export SPRING_DATASOURCE_USERNAME=root
export SPRING_DATASOURCE_PASSWORD=your_password
```

```powershell
# Windows PowerShell
$env:SPRING_DATASOURCE_USERNAME="root"
$env:SPRING_DATASOURCE_PASSWORD="your_password"
```

### 3. Run the backend

```bash
cd BookMyShowBE
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
```

The API starts at `http://localhost:8080`. The database and tables are created automatically.

### 4. Load sample data

After the first run, execute the SQL seed file in `BookMyShowBE/src/main/resources/` using MySQL Workbench or the `mysql` CLI. Sample shows are dated for the day after you run it.

### 5. Run the frontend

In a second terminal, from the repository root:

```bash
cd BookMyShowFE
python -m http.server 5500    # Windows: py -m http.server 5500
```

Open `http://localhost:5500`.

## API Reference

Base URL: `http://localhost:8080/api/v1`

| Method | Endpoint                          | Description               |
|--------|-----------------------------------|---------------------------|
| GET    | `/movies`                         | List active movies        |
| GET    | `/theatres?city={city}`           | List theatres in a city   |
| GET    | `/shows?city={city}&date={date}`  | Shows for a city and date |
| POST   | `/profiles`                       | Create a profile          |
| GET    | `/profiles/login?identifier={id}` | Log in by email or phone  |
| GET    | `/profiles/{profileId}/bookings`  | Booking history           |
| POST   | `/bookings/shows/{showId}`        | Book seats                |
| POST   | `/bookings/{bookingId}`           | Get one booking           |
| POST   | `/bookings/{bookingId}/cancel`    | Cancel a booking          |

**Create a profile**

```json
{ "name": "Asha", "email": "asha@mail.com", "phone": "9876543210" }
```

**Book seats**

```json
{ "profileId": 1, "seatLabels": ["A1", "A2"] }
```

**Cancel a booking:** the body is the profile ID as a plain number, for example `1`.

## Known Limitations

- There is no authentication. Anyone who knows an email or phone number can access that profile.
- The seat map does not yet mark already booked seats. The server still rejects them.
- Duplicate profiles and simultaneous booking conflicts return `500` instead of `409`.
- The 8-seat limit per booking is not yet enforced.

## Roadmap

- [ ] Spring Security with JWT
- [ ] Unit and integration tests
- [ ] Swagger / OpenAPI documentation
- [ ] Docker Compose setup
- [ ] Payment integration
