# 🎬 Cinema Ticket Booking System

A simple full-stack web application to book cinema tickets online, built using **Spring Boot** and **Java** as part of my learning journey in backend development. This project helped me understand and practice core concepts like REST APIs, Spring Security, database design, and layered architecture.

> 🧑‍💻 This is a personal/academic project built to strengthen my Java and Spring Boot skills.

---

## 📌 About the Project

This is a Cinema Ticket Booking System where users can:
- Browse available movies and showtimes
- Select seats and book tickets
- View their booking history

Admins can:
- Add/manage movies, theatres, and shows
- View all bookings

The main goal of this project was to learn how a real-world backend application is structured — from database design to REST API development and authentication.

---

## ✨ Features

- User Registration & Login (JWT-based authentication)
- Browse movies and available showtimes
- Seat selection and ticket booking
- Prevents double booking of the same seat
- View past bookings
- Admin panel to manage movies and shows

---

## 🛠 Tech Stack

- **Language:** Java
- **Framework:** Spring Boot, Spring MVC, Spring Security
- **Database:** MySQL
- **ORM:** Spring Data JPA (Hibernate)
- **Build Tool:** Maven
- **Others:** Lombok, JWT, Postman (for testing APIs)

---

## 📚 What I Learned / Practiced

- Building REST APIs using Spring Boot
- Implementing authentication using Spring Security & JWT
- Designing a relational database schema (Movies, Shows, Seats, Bookings)
- Using Spring Data JPA for database operations
- Handling exceptions using `@ControllerAdvice`
- Structuring a project using layered architecture (Controller → Service → Repository)
- Testing APIs using Postman

---

## 🚀 How to Run This Project

### Prerequisites
- Java 17 (or above)
- Maven
- MySQL

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/cinema-ticket-booking.git

# 2. Go into the project folder
cd cinema-ticket-booking

# 3. Update database details in
# src/main/resources/application.properties

# 4. Run the project
mvn spring-boot:run
```

App will run on: `http://localhost:8080`

### application.properties example
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/cinema_db
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
```

---

## 📡 Sample API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and get JWT token |
| GET | `/api/movies` | Get list of movies |
| GET | `/api/shows/{movieId}` | Get shows for a movie |
| POST | `/api/bookings` | Book a ticket |
| GET | `/api/bookings/history` | View booking history |

---


