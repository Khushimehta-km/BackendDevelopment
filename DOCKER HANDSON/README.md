# Docker Hands-on Practical

## Overview
This repository contains my hands-on practice with Docker, including creating a Docker image using a Dockerfile, running containers, and understanding basic Docker commands.

## Practical: Java Application Using Dockerfile

### Objective
To create a Docker image for a simple Java application using a Dockerfile and execute it inside a Docker container.

### Project Structure
```text
DOCKERHANDSON/
└── java-docker/
    ├── Dockerfile
    ├── Hello.java
    └── message.txt
```

### Technologies Used
- Docker Desktop
- Ubuntu 22.04
- Java JDK 17
- Windows Command Prompt

### Dockerfile
```dockerfile
FROM ubuntu:22.04

RUN apt update && apt install -y openjdk-17-jdk

WORKDIR /home/app

COPY Hello.java .
COPY message.txt .

RUN javac Hello.java

CMD ["java", "Hello"]
```

### Java Program
```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello from Dockerfile automation");
    }
}
```

### Steps Performed

1. Created a Java program named `Hello.java`.
2. Created a `message.txt` file.
3. Wrote a Dockerfile to configure the Ubuntu base image and install Java JDK 17.
4. Copied the Java source file and text file into the Docker image.
5. Compiled the Java program using `javac`.
6. Built a Docker image.
7. Ran the application inside a Docker container.
8. Verified the files and application output.

### Docker Commands Used

**Build Docker Image**
```bash
docker build -t java-app:1.0 .
```

**View Docker Images**
```bash
docker images
```

**Run Docker Container**
```bash
docker run --rm java-app:1.0
```

**Access Container Terminal**
```bash
docker run -it java-app:1.0 bash
```

**Check Working Directory**
```bash
pwd
```

**List Files**
```bash
ls
```

**Read Text File**
```bash
cat message.txt
```

### Expected Output
```text
Hello from Dockerfile automation
```

### Concepts Learned
- Docker images and containers
- Dockerfile instructions: `FROM`, `RUN`, `WORKDIR`, `COPY`, and `CMD`
- Building custom Docker images
- Running Java applications inside containers
- Accessing container terminals
- Understanding Docker image layers and build caching

## Learning Outcome
Successfully created and executed a Dockerized Java application using a custom Dockerfile and learned the fundamentals of containerization.

---

**Author:** Khushi Mehta  
**GitHub:** [Khushimehta-km](https://github.com/Khushimehta-km)
