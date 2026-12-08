
# ProjectFlow – Project Management Application

<p align="center">
  <strong>A web application for organizing projects, managing tasks and tracking progress.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-Frontend-DD0031?logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/Spring%20Boot-Backend-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white" alt="Java" />
</p>

---

## 📌 Overview

**ProjectFlow** is a web-based project management application developed to centralize project organization and simplify task tracking.

The application provides a structured environment where users can manage projects, organize tasks and subtasks, assign responsibilities and monitor progress through an intuitive Kanban board and dashboard.

The project was developed as part of an engineering internship at **Attijari Bank Tunisia – IT Department (DSI)**.

## ✨ Main Features

### 📁 Project Management

- Create, view, update and delete projects.
- Centralize project information.
- Organize activities within individual projects.

### 📋 Task & Subtask Management

- Create and manage tasks associated with projects.
- Organize work into smaller subtasks.
- Assign tasks to responsible users when enabled.
- Track task progress through status updates.

### 📊 Kanban Board

- Visualize tasks according to their current status.
- Organize activities into workflow columns:
  - To Do
  - In Progress
  - Completed
- Monitor project progress more easily.

### 🔎 Filtering & Dashboard

- Filter projects and tasks using available criteria.
- Display summarized project information.
- Monitor task distribution and completion progress.

### 🔐 Authentication & Access Management

- Authentication and role-based access management according to the implemented application configuration.

## 🏗️ Architecture

ProjectFlow follows a three-layer architecture that separates the frontend, backend and database.

```mermaid
flowchart TD
    U[User]
    F[Frontend - Angular]
    B[Backend - Spring Boot]
    D[(MySQL Database)]

    U --> F
    F <-->|HTTP / JSON| B
    B <-->|JPA / SQL| D
```

| Component       | Technology   | Responsibility                  |
| --------------- | ------------ | ------------------------------- |
| Frontend        | Angular      | User interface and interactions |
| Backend         | Spring Boot  | Business logic and REST APIs    |
| Database        | MySQL        | Data persistence                |
| Version Control | Git & GitHub | Source code management          |

## 🛠️ Technology Stack

**Frontend**

- Angular
- TypeScript
- HTML5
- CSS3

**Backend**

- Java
- Spring Boot
- Spring Data JPA
- REST APIs

**Database**

- MySQL

**Development & Collaboration**

- Git
- GitHub
- Webhook.site
- GitHub Actions / CI concepts
- UML

## ⚙️ Installation & Setup

Follow these steps to run the application locally.

### Prerequisites

Make sure you have installed:

- Node.js and npm
- Angular CLI
- JDK
- Maven
- MySQL Server

### 1. Clone the repository

```bash
git clone https://github.com/Badisaouadi/ProjectFlow.git

cd ProjectFlow
```

### 2. Configure the database

Create a MySQL database for the application.

```sql
CREATE DATABASE projectflow;
```

Configure your backend database connection in `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/projectflow
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD
```

Replace the credentials with your local MySQL configuration.

### 3. Run the backend

Navigate to the Spring Boot backend directory:

```bash
cd path/to/backend
```

Run the application using Maven:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

### 4. Run the frontend

Open another terminal and navigate to the Angular frontend directory:

```bash
cd path/to/frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
ng serve
```

Open your browser at:

```text
http://localhost:4200
```

*Note: Adapt the frontend and backend paths to the actual repository structure. Configure the Angular API URL to match your backend address.*

## 🔄 Version Control & Continuous Integration

Git and GitHub were used to manage source code and track project changes.

The project also involved:

- GitHub repository management.
- Webhook configuration and testing using Webhook.site.
- Exploration of automated backend compilation.
- Introduction to Continuous Integration (CI) concepts.

## 📐 Software Design

The project was supported by UML modeling to describe its structure and behavior.

The design documentation includes:

- Use Case Diagram.
- Class Diagram.
- Sequence Diagram.
- Deployment Diagram.
- Conceptual Data Model.

## 🎓 Internship Context

| Information          | Details                              |
| -------------------- | ------------------------------------ |
| Project              | ProjectFlow                          |
| Organization         | Attijari Bank Tunisia                |
| Department           | Information Systems Department (DSI) |
| Internship Period    | July 15 – August 31, 2026            |
| Academic Institution | ESPRIT                               |
| Developer            | Badis Aouadi                         |

This project provided practical experience in full-stack web development, software architecture, database management, UML modeling and version control.

## 🚀 Future Improvements

Potential improvements include:

- Advanced notifications.
- Exportable project reports.
- More detailed deadline management.
- Automated production deployment.
- Extended project analytics.

## 👨‍💻 Author

**Badis Aouadi**

Engineering Student – Data Science at ESPRIT, Tunisia.

- LinkedIn: [Badis Aouadi](https://www.linkedin.com/in/badis-aouadi-58288a322/)
- GitHub: [@Badisaouadi](https://github.com/Badisaouadi)
- Email: [aouadibadis72@gmail.com](mailto:aouadibadis72@gmail.com)

---

<p align="center">
  <strong>ProjectFlow – Organize. Track. Achieve.</strong>
</p>
