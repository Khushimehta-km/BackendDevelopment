# Backend Development

Welcome to my **Backend Development** repository! This repository contains my coursework, practical laboratory experiments, assignments, theoretical tasks, and hands-on projects completed as part of my B.Tech Computer Science Engineering curriculum.

The purpose of this repository is to document my learning journey and maintain all backend development coursework in one organized place.

---

## 📌 Table of Contents

1. [About](#-about)
2. [Repository Structure](#-repository-structure)
3. [Assignments](#-assignments)
4. [Laboratory Experiments](#-laboratory-experiments)
5. [Theory](#-theory)
6. [Docker Hands-On](#-docker-hands-on)
7. [Technologies and Tools](#️-technologies-and-tools)
8. [Learning Objectives](#-learning-objectives)
9. [Author](#-author)

---

## 📖 About

This repository is maintained as part of my Backend Development course.

It includes practical implementations and theoretical concepts related to:

- Backend development fundamentals
- Web application development
- Server-side programming
- APIs and database management
- Docker and containerization
- Development tools and workflows

Each folder represents a different part of my coursework and practical learning.

---

## 📂 Repository Structure

```text
BackendDevelopment/
│
├── ASSIGNMENT 1/
│   └── Assignment files
│
├── LAB/
│   └── Laboratory experiments
│
├── THEORY/
│   └── Theory assignments and tasks
│
├── DOCKER HANDSON/
│   │
│   ├── DockerFile
│   ├── Main.java
│   │
│   └── java-docker/
│       ├── Dockerfile
│       ├── Hello.java
│       └── message.txt
│
└── README.md
```

---

## 📝 Assignments

The `ASSIGNMENT 1` directory contains assignment work completed as part of the course.

📁 [Open Assignment 1](https://github.com/Khushimehta-km/BackendDevelopment/tree/main/ASSIGNMENT%201)

---

## 🧪 Laboratory Experiments

The `LAB` directory contains practical laboratory experiments and their implementations.

These experiments help develop hands-on understanding of backend development concepts and tools.

📁 [Explore Laboratory Experiments](https://github.com/Khushimehta-km/BackendDevelopment/tree/main/LAB)

---

## 📚 Theory

The `THEORY` directory contains theoretical assignments, tasks, and learning materials related to the course.

📁 [Explore Theory](https://github.com/Khushimehta-km/BackendDevelopment/tree/main/THEORY)

---

## 🐳 Docker Hands-On

The `DOCKER HANDSON` directory contains practical work related to Docker and Dockerfile-based application containerization.

### Practical: Running a Java Application Using Dockerfile

**Objective:** To automate the creation of a Docker image and execute a Java application inside a Docker container.

**Technologies Used:**
- Docker
- Ubuntu 22.04
- OpenJDK 17
- Java

**Concepts Covered:**

- Dockerfile creation and instructions
- Base image selection using `FROM`
- Installing dependencies using `RUN`
- Setting working directories using `WORKDIR`
- Copying files using `COPY`
- Compiling Java applications inside Docker
- Building Docker images
- Running Docker containers
- Overriding the default `CMD`
- Docker image layers and caching

**Project Files:**

| File | Description |
|---|---|
| Dockerfile | Defines the Docker image configuration |
| Hello.java | Java application |
| message.txt | Additional text file copied into the container |

**Run the application:**

```bash
docker build -t java-app:1.0 .
docker run --rm java-app:1.0
```

**Expected Output:**

```text
Hello from Dockerfile automation
```

📁 [View Docker Practical in this Repository](https://github.com/Khushimehta-km/BackendDevelopment/tree/main/DOCKER%20HANDSON/java-docker)

🔗 [View Separate DOCKERHANDSON Repository](https://github.com/Khushimehta-km/DOCKERHANDSON)

---

## 🛠️ Technologies and Tools

The following technologies and tools are explored through coursework and practical implementations:

- **Programming:** Java, JavaScript
- **Web Development:** HTML, CSS
- **Backend Development:** Node.js, Express.js
- **Containerization:** Docker, Dockerfile, Ubuntu
- **APIs:** REST APIs
- **Databases:** Database fundamentals and connectivity
- **Development Tools:** Git, GitHub, Postman

---

## 🎯 Learning Objectives

Through this coursework, I aim to develop an understanding of:

- Backend development fundamentals
- Client-server architecture
- Server-side programming
- REST API development
- Database connectivity and management
- Authentication and authorization
- Backend security concepts
- Application containerization
- Version control using Git and GitHub
- Application deployment and management

---

## 👩‍💻 Author

**Khushi Mehta**

B.Tech – Computer Science Engineering

GitHub: [@Khushimehta-km](https://github.com/Khushimehta-km)

---

⭐ This repository is continuously updated as I learn, practice, and explore new concepts in Backend Development.
