# 🍽️ ShareBite – Share Food, Spread Kindness

> Connecting communities, reducing food waste, and making every meal count.

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![React](https://img.shields.io/badge/React-JavaScript-blue)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1)
![Status](https://img.shields.io/badge/Status-Under%20Development-yellow)

## 📖 About the Project

**ShareBite** is a community-driven food-sharing platform designed to bridge the gap between individuals with surplus food and those in need.

The platform enables users to list excess food, request available meals, coordinate pickups, and build a trustworthy food-sharing community through reviews and ratings.

By leveraging modern full-stack technologies, ShareBite aims to provide a secure, efficient, and user-friendly solution that promotes food sustainability, social responsibility, and community engagement.

## 🎯 Project Objectives

- Reduce food wastage through effective redistribution.
- Connect food donors with recipients.
- Simplify food donation and request management.
- Enable convenient food pickup coordination.
- Build trust through reviews and ratings.
- Promote sustainable and responsible food consumption.

## ✨ Key Features

### User Management
- User registration and authentication.
- User profile management.
- Address management.
- Secure access to platform functionalities.

### Food Listing
- Create, update, and manage food listings.
- Specify food quantity, description, and expiry details.
- Track food availability.
- Browse and filter available food listings.

### Food Request
- Request food from available listings.
- Accept or reject food requests.
- Track request status.

### Pickup Management
- Schedule and coordinate food pickups.
- View pickup location and details.
- Track pickup status and completion.

### Notifications
- Food request notifications.
- Request acceptance and rejection alerts.
- Pickup reminders and status updates.

### Reviews and Ratings
- Submit feedback after successful food exchanges.
- Rate user experiences.
- Promote transparency and community trust.

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, HTML5, CSS3, JavaScript |
| Backend | Java 17, Spring Boot |
| ORM | Hibernate, Spring Data JPA |
| Database | MySQL |
| API Architecture | RESTful APIs |
| Authentication | Spring Security, JWT (planned) |
| API Documentation | Swagger / OpenAPI |
| API Testing | Postman |
| Build Tool | Maven |
| Version Control | Git and GitHub |
| Development Tools | IntelliJ IDEA, Eclipse, VS Code |

## 🏗️ System Architecture

ShareBite follows a layered architecture to ensure separation of concerns, maintainability, and scalability.

```text
          React Frontend
                |
           REST APIs
                |
         Controller Layer
                |
          Service Layer
                |
        Repository Layer
                |
         Hibernate / JPA
                |
          MySQL Database
```

## 📂 Project Structure

```text
ShareBite/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/sharebite/
│   │   │   │   ├── controllers/
│   │   │   │   ├── services/
│   │   │   │   ├── repositories/
│   │   │   │   ├── entities/
│   │   │   │   ├── dtos/
│   │   │   │   ├── exceptions/
│   │   │   │   └── config/
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── assets/
│   ├── public/
│   └── package.json
├── database/
├── docs/
├── .gitignore
└── README.md
```

## 🗄️ Database Design

The proposed database consists of seven primary entities:

| Entity | Description |
|---|---|
| User | Stores user account and profile information |
| Address | Stores user address and location details |
| FoodListing | Stores available food donation details |
| FoodRequest | Manages requests for listed food |
| Pickup | Stores pickup scheduling and status |
| Notification | Manages user alerts and updates |
| Review | Stores user feedback and ratings |

## 🔄 Application Workflow

1. A user registers and logs into the platform.
2. A donor creates a food listing with relevant details.
3. A recipient browses available food listings.
4. The recipient submits a food request.
5. The donor accepts or rejects the request.
6. Upon acceptance, pickup details are coordinated.
7. The food exchange is completed.
8. Users provide reviews and ratings.

## ⚙️ Getting Started

### Prerequisites

Ensure the following software is installed:

- Java JDK 17
- Maven
- Node.js and npm
- MySQL Server
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ShareBite.git
cd ShareBite
```

### 2. Configure the Database

Create a MySQL database:

```sql
CREATE DATABASE sharebite;
```

Configure the database connection in the backend's `application.properties` file:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/sharebite
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Set `DB_USERNAME` and `DB_PASSWORD` as local environment variables.

### 3. Run the Backend

```bash
cd backend
mvn spring-boot:run
```

Default backend URL:

```text
http://localhost:8080
```

### 4. Run the Frontend

Open another terminal from the project root:

```bash
cd frontend
npm install
npm run dev
```

Default frontend URL:

```text
http://localhost:5173
```

### 5. API Documentation

Once Swagger is configured, REST APIs can be explored and tested at:

```text
http://localhost:8080/swagger-ui/index.html
```

## 🤝 Collaboration Guidelines

This project follows a feature-branch development workflow.

- The `main` branch contains stable and tested code.
- Developers work on separate feature branches.
- All major changes are merged through pull requests.
- Code must be reviewed and tested before merging.
- Sensitive credentials must never be committed.

### Branch Naming Convention

```text
feature/user-management
feature/food-listing
feature/food-request
feature/pickup-management
feature/notifications
feature/reviews
fix/bug-description
```

### Contribution Workflow

```bash
git switch main
git pull origin main

git switch -c feature/feature-name

git add .
git commit -m "Implemented feature-name"

git push -u origin feature/feature-name
```

Create a pull request on GitHub for review and integration.

## 📌 Development Roadmap

- [ ] Project setup and requirement analysis
- [ ] ER diagram and database design
- [ ] Hibernate entity implementation
- [ ] User authentication and authorization
- [ ] Food listing module
- [ ] Food request module
- [ ] Pickup management module
- [ ] Notification module
- [ ] Reviews and ratings module
- [ ] React frontend development
- [ ] Frontend and backend integration
- [ ] API testing and validation
- [ ] Deployment and documentation

## 🚀 Future Enhancements

- Subscription-based premium features.
- Location-based food discovery.
- Google Maps integration.
- Real-time notifications.
- NGO and restaurant partnerships.
- Food donation analytics dashboard.
- AI-based food recommendations.
- Docker-based deployment.
- Microservices architecture for improved scalability.

## 👩‍💻 Development Team

| Team Member | Role |
|---|---|
| Katyayni Rajput | Full Stack Developer |
| Teammate Name | Full Stack Developer |

**Institute:** IACSD, Akurdi, Pune  
**Programme:** C-DAC Advanced Computing  
**Project Type:** Academic Full Stack Development Project

## 📍 Project Status

🚧 Currently under active development.

This project is being developed as part of the C-DAC Advanced Computing programme, with a focus on practical full-stack development, collaborative software engineering, and solving real-world problems.

---

**ShareBite — Because good food deserves to be shared. ❤️**

