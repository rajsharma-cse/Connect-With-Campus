
# 🎓 Connect With Campus – Smart College Issue Management System

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

## 📖 Overview

**Connect With Campus** is a smart college issue management platform designed to streamline communication between students, faculty members, and college administrators.

The platform enables students to report campus-related issues, upload supporting evidence, and track complaint resolution status. Faculty members and administrators can manage complaints, assign them to relevant departments, and update their resolution progress.

The application uses a secure Spring Boot backend with RESTful APIs, JWT-based authentication, Role-Based Access Control (RBAC), and MySQL database integration.

---

## 🎯 Problem Statement

Traditional college complaint management systems often rely on manual processes, paperwork, and informal communication.

These approaches can result in:

- Delayed complaint resolution.
- Lack of transparency.
- Difficulty tracking complaint status.
- Inefficient communication between students and authorities.
- Lack of centralized complaint records.
- Unclear departmental responsibilities.

Connect With Campus addresses these challenges by providing a centralized digital platform for campus issue management.

---

## 🌟 Key Features

### 👨‍🎓 Student Portal

- Secure registration and login.
- Submit campus-related complaints.
- Select relevant complaint categories.
- Upload supporting images and evidence.
- Track complaint resolution status.
- View previously submitted complaints.
- Monitor updates provided by authorities.

### 👨‍🏫 Faculty Portal

- View assigned complaints.
- Manage department-specific issues.
- Update complaint resolution status.
- Review supporting evidence.
- Coordinate with college administrators.

### 👨‍💼 Admin Portal

- Manage students and faculty members.
- View and manage campus complaints.
- Assign complaints to relevant departments.
- Monitor complaint resolution progress.
- Manage user roles and permissions.
- Maintain centralized complaint records.

### 🔐 Authentication & Authorization

- JWT-based authentication.
- Spring Security integration.
- Role-Based Access Control (RBAC).
- Protected REST API endpoints.
- Role-specific access permissions.

### 📂 Evidence Management

- Upload supporting images and documents.
- Associate evidence with individual complaints.
- Allow authorized users to review evidence.
- Improve transparency during complaint resolution.

### 📊 Complaint Tracking

- Centralized complaint management.
- Department-based complaint assignment.
- Complaint status monitoring.
- Improved accountability and transparency.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[Student] --> D[Frontend Interface]
    B[Faculty] --> D
    C[Administrator] --> D

    D -->|REST API Requests| E[Spring Boot Backend]
    E --> F[Spring Security]
    F --> G[JWT Authentication]
    G --> H[Role-Based Access Control]

    H --> I[Controller Layer]
    I --> J[Service Layer]
    J --> K[Repository Layer]
    K --> L[(MySQL Database)]

    J --> M[Evidence Management]
    J --> N[Complaint Management]
    J --> O[Department Assignment]
```

---

## 🔄 Complaint Resolution Workflow

```mermaid
flowchart TD
    A[Student Login] --> B[Submit Complaint]
    B --> C[Upload Supporting Evidence]
    C --> D[Complaint Registered]
    D --> E[Admin Reviews Complaint]
    E --> F[Assign to Relevant Department]
    F --> G[Faculty Reviews Issue]
    G --> H[Update Complaint Status]
    H --> I{Issue Resolved?}
    I -->|No| G
    I -->|Yes| J[Mark as Resolved]
    J --> K[Student Views Updated Status]
```

---

## 💻 Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Java |
| Backend Framework | Spring Boot |
| Security Framework | Spring Security |
| Authentication | JSON Web Token (JWT) |
| Authorization | Role-Based Access Control |
| ORM | Hibernate, Spring Data JPA |
| Database | MySQL |
| Frontend | HTML, CSS, JavaScript |
| API Architecture | RESTful APIs |
| Build Tool | Maven |
| API Testing | Postman |
| Version Control | Git, GitHub |
| Development Tools | IntelliJ IDEA, VS Code |

---

## 🧩 Backend Architecture

The application follows a layered architecture to improve maintainability, scalability, and separation of concerns.

```mermaid
graph TD
    A[Client Request] --> B[Controller Layer]
    B --> C[Service Layer]
    C --> D[Repository Layer]
    D --> E[(MySQL Database)]
    E --> D
    D --> C
    C --> B
    B --> F[JSON Response]
```

| Layer | Responsibility |
|---|---|
| Controller | Handles HTTP requests and responses |
| Service | Implements business logic |
| Repository | Handles database operations |
| Entity | Represents database tables |
| DTO | Transfers structured data between layers |
| Security | Handles authentication and authorization |
| Configuration | Manages application configurations |

---

## 🔐 Role-Based Access Control

| Functionality | Student | Faculty | Admin |
|---|:---:|:---:|:---:|
| Submit Complaints | ✅ | ❌ | ❌ |
| Upload Evidence | ✅ | ❌ | ❌ |
| Track Own Complaints | ✅ | ❌ | ❌ |
| View Assigned Complaints | ❌ | ✅ | ✅ |
| Update Complaint Status | ❌ | ✅ | ✅ |
| Assign Departments | ❌ | ❌ | ✅ |
| Manage Users | ❌ | ❌ | ✅ |
| View All Complaints | ❌ | ❌ | ✅ |

---

## 🔑 JWT Authentication Workflow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant SpringBoot
    participant Database

    User->>Frontend: Enter login credentials
    Frontend->>SpringBoot: Authentication request
    SpringBoot->>Database: Verify user credentials
    Database-->>SpringBoot: User details
    SpringBoot-->>Frontend: JWT access token
    Frontend->>SpringBoot: Request with Bearer token
    SpringBoot->>SpringBoot: Validate JWT and user role
    SpringBoot-->>Frontend: Authorized response
```

---

## 🔌 REST API Modules

The backend provides RESTful APIs for the following modules:

| Module | Functionality |
|---|---|
| Authentication | User registration and login |
| User Management | Manage user information and roles |
| Complaint Management | Create, retrieve and manage complaints |
| Evidence Management | Upload and retrieve complaint evidence |
| Department Management | Manage departmental assignments |
| Status Management | Update complaint resolution status |
| Administration | Monitor and manage campus issues |

### HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Create new resources |
| PUT | Update existing resources |
| PATCH | Partially update resources |
| DELETE | Remove resources |

---

## 🗄️ Conceptual Database Design

```mermaid
erDiagram
    USER ||--o{ COMPLAINT : submits
    DEPARTMENT ||--o{ COMPLAINT : handles
    COMPLAINT ||--o{ EVIDENCE : contains

    USER {
        long id PK
        string name
        string email
        string password
        string role
    }

    COMPLAINT {
        long id PK
        string title
        string description
        string category
        string status
        datetime createdAt
        long userId FK
        long departmentId FK
    }

    DEPARTMENT {
        long id PK
        string name
    }

    EVIDENCE {
        long id PK
        string fileName
        string filePath
        long complaintId FK
    }
```

---

## 📂 Project Directory Structure

Illustrative Spring Boot project structure:

```text
Connect-With-Campus/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── campus/
│   │   │           ├── controller/
│   │   │           ├── service/
│   │   │           ├── repository/
│   │   │           ├── entity/
│   │   │           ├── dto/
│   │   │           ├── security/
│   │   │           ├── config/
│   │   │           └── exception/
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       ├── templates/
│   │       └── application.properties
│   │
│   └── test/
│
├── images/
├── pom.xml
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Java JDK compatible with the project
- Maven
- MySQL Server
- Git
- IntelliJ IDEA or VS Code
- Postman (Optional)

### 1. Clone the Repository

```bash
git clone https://github.com/rajsharma-cse/Connect-With-Campus.git
cd Connect-With-Campus
```

### 2. Configure MySQL Database

Create a database in MySQL:

```sql
CREATE DATABASE connect_with_campus;
```

### 3. Configure Application Properties

Update the database configuration in:

`src/main/resources/application.properties`

Example configuration:

```properties
spring.application.name=connect-with-campus

spring.datasource.url=jdbc:mysql://localhost:3306/connect_with_campus
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8080
```

Configure the required database credentials and JWT secret through environment variables according to the project's security configuration.

Never commit sensitive credentials to GitHub.

### 4. Install Dependencies

```bash
mvn clean install
```

### 5. Run the Application

```bash
mvn spring-boot:run
```

The application should be available at:

```text
http://localhost:8080
```

---

## 🧪 API Testing

Postman can be used to test the REST APIs.

Testing scenarios include:

- User registration and authentication.
- JWT token validation.
- Role-based endpoint authorization.
- Complaint submission and retrieval.
- Evidence upload.
- Department assignment.
- Complaint status updates.
- Invalid request handling.

For protected endpoints, include the JWT token in the authorization header:

```text
Authorization: Bearer YOUR_JWT_TOKEN
```

---

## 🛡️ Security Practices

- JWT-based stateless authentication.
- Role-based endpoint authorization.
- Secure access to complaint information.
- Separation of authentication and business logic.
- Environment-based credential configuration.
- Restricted access to administrative operations.

---

## 🧠 Technical Challenges & Solutions

| Challenge | Solution |
|---|---|
| Secure user authentication | Spring Security and JWT |
| Unauthorized resource access | Role-Based Access Control |
| Managing multiple user roles | Role-specific authorization |
| Tracking complaint progress | Centralized status management |
| Department coordination | Department-based complaint assignment |
| Maintaining backend code | Layered architecture |
| Managing supporting evidence | File upload and complaint association |
| Persistent complaint records | MySQL and Spring Data JPA |

---

## 🎯 Project Objectives

- Digitize college complaint management.
- Improve communication between students and authorities.
- Increase transparency and accountability.
- Reduce manual administrative processes.
- Improve complaint resolution efficiency.
- Provide secure access to campus services.
- Maintain centralized complaint records.

---

## 📈 Future Enhancements

- AI-powered complaint classification.
- Automatic complaint prioritization.
- Email and SMS notifications.
- Real-time notifications using WebSocket.
- Advanced administrative analytics dashboard.
- Complaint resolution deadline tracking.
- Mobile application integration.
- Cloud-based evidence storage.
- AI-powered campus assistance chatbot.
- Docker-based deployment.
- Microservices architecture.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a new feature branch.

```bash
git checkout -b feature/new-feature
```

3. Commit your changes.

```bash
git add .
git commit -m "Added new feature"
```

4. Push your changes.

```bash
git push origin feature/new-feature
```

5. Open a Pull Request.

---

## 👨‍💻 Developer

### Raj Sharma

- 🎓 B.Tech – Computer Science & Engineering
- 🏫 United University, Prayagraj, India
- 💻 Java Developer | Backend Developer
- 🌱 Learning Artificial Intelligence and Machine Learning
- 🔗 GitHub: [rajsharma-cse](https://github.com/rajsharma-cse)

### Technical Expertise

- Java
- Spring Boot
- Spring Security
- RESTful APIs
- JWT Authentication
- MySQL
- Spring Data JPA
- Git and GitHub

---

## ⭐ Support

If you find this project useful, consider giving it a star on GitHub.

---

<p align="center">
  🎓 Connecting Students, Faculty and Administration Through Technology
</p>

<p align="center">
  Developed by Raj Sharma
</p>
