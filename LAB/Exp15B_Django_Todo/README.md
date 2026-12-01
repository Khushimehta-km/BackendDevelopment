\# Django Todo Application – Docker Deployment



\## 1. Aim



To containerize a Django Todo Application using Docker and understand Docker images, containers, port mapping, bind mounts, and data persistence.



\## 2. Technologies Used



\- Python 3.12

\- Django 6.1.3

\- SQLite3

\- Docker

\- Docker Desktop



\## 3. Project Structure



```text

Exp15B\_Django\_Todo/

│

├── todo/

├── todo\_project/

├── manage.py

├── requirements.txt

├── Dockerfile

├── .dockerignore

├── db.sqlite3

└── docker-data/

&#x20;   └── db.sqlite3

```



\## 4. Dockerfile



```dockerfile

FROM python:3.12-slim



WORKDIR /app



COPY requirements.txt .



RUN pip install --no-cache-dir -r requirements.txt



COPY . .



ENV DB\_PATH=/app/data/db.sqlite3



EXPOSE 8000



CMD \["python", "manage.py", "runserver", "0.0.0.0:8000"]

```



\### Dockerfile Explanation



\- `FROM`: Uses Python 3.12 slim as the base image.

\- `WORKDIR`: Sets `/app` as the working directory.

\- `COPY`: Copies requirements and project files into the image.

\- `RUN`: Installs the required Python dependencies.

\- `ENV`: Sets the database path inside the container.

\- `EXPOSE`: Documents port 8000.

\- `CMD`: Starts the Django development server.



\## 5. Building the Docker Image



```cmd

docker build -t django-todo:v1 .

```



This command builds a Docker image named `django-todo` with tag `v1`.



To verify:



```cmd

docker images

```



\## 6. Running the Docker Container



```cmd

docker run -d --name django-todo -p 8080:8000 -v "E:\\BACKEND DEVELOPMENT\\LAB\\Exp15B\_Django\_Todo\\docker-data:/app/data" django-todo:v1

```



\### Command Explanation



\- `-d`: Runs the container in detached mode.

\- `--name`: Assigns the name `django-todo`.

\- `-p 8080:8000`: Maps host port 8080 to container port 8000.

\- `-v`: Mounts the host's `docker-data` directory into `/app/data` inside the container.



The application can be accessed at:



\*\*http://localhost:8080\*\*



\## 7. Database Migration



```cmd

docker exec django-todo python manage.py migrate

```



This applies Django migrations and creates the required database tables.



\## 8. Container Verification



```cmd

docker ps

```



Displays running containers.



```cmd

docker logs django-todo

```



Displays container logs.



```cmd

docker exec django-todo python manage.py check

```



Checks the Django project for configuration issues.



\## 9. Data Persistence Using Bind Mount



A bind mount was used to store the SQLite database on the host machine.



Host path:



```text

E:\\BACKEND DEVELOPMENT\\LAB\\Exp15B\_Django\_Todo\\docker-data

```



Container path:



```text

/app/data

```



The database file was stored at:



```text

docker-data/db.sqlite3

```



\### Persistence Testing Steps



1\. Started the Django Todo application inside a Docker container.

2\. Created a test task named `Docker Persistence Test`.

3\. Stopped and removed the Docker container.

4\. Created a new container using the same bind mount.

5\. Opened the application again at `http://localhost:8080`.

6\. Verified that the previously created task was still available.



\*\*Result:\*\* The task remained available after container recreation, demonstrating successful data persistence through a bind mount.



\## 10. Useful Docker Commands



| Command | Purpose |

|---|---|

| `docker images` | Lists Docker images |

| `docker ps` | Lists running containers |

| `docker ps -a` | Lists all containers |

| `docker stop django-todo` | Stops the container |

| `docker rm django-todo` | Removes the container |

| `docker logs django-todo` | Displays container logs |

| `docker exec django-todo python manage.py check` | Executes a Django check inside the container |



\## 11. Conclusion



Successfully containerized and ran the Django Todo Application using Docker. Learned how to build Docker images, run and manage containers, map ports, execute commands inside containers, and preserve SQLite database records using bind mounts.



The persistence test confirmed that application data remains available even after the Docker container is removed and recreated.

