Here's a full step-by-step Docker + Spring Boot + MySQL setup guide, including all files, commands, and structure documentation.

📁 Project Structure:

studentapp/
├── src/
│   └── main/
│       ├── java/com/studentapp/
│       │   ├── StudentAppApplication.java
│       │   ├── controller/StudentController.java
│       │   ├── entity/Student.java
│       │   └── repository/StudentRepository.java
│       └── resources/
│           └── application.properties
├── Dockerfile
├── docker-compose.yml
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md (optional)


🧾 1. Dockerfile (builds Spring Boot app)
# Use Maven image to build the application
FROM maven:3.8.5-openjdk-17 AS build
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

# Use OpenJDK image to run the app
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]

# Use the following command to build the Docker image
🧾 2. docker-compose.yml

version: '3.8'

services:
mysql:
image: mysql:8.0
container_name: mysql-container
restart: always
environment:
MYSQL_DATABASE: studentdb
MYSQL_ROOT_PASSWORD: Gaurav@9421
ports:
- "3307:3306"
volumes:
- mysql_data:/var/lib/mysql
healthcheck:
test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
interval: 10s
timeout: 5s
retries: 5

studentapp:
build: .
container_name: studentapp-container
depends_on:
mysql:
condition: service_healthy
ports:
- "8080:8080"
environment:
SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/studentdb
SPRING_DATASOURCE_USERNAME: root
SPRING_DATASOURCE_PASSWORD: Gaurav@9421

volumes:
mysql_data:
🧾 3. application.properties
# Spring Boot application properties
spring.datasource.url=jdbc:mysql://localhost:3307/studentdb
spring.datasource.username=root
spring.datasource.password=Gaurav@9421
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=8080

📝 4. StudentAppApplication.java
📜 Common Docker Commands
Task	Command
Build and run containers	docker-compose up --build
Stop containers	Ctrl + C or docker-compose down
View running containers	docker ps
View MySQL logs	docker logs mysql-container
View Spring Boot logs	docker logs studentapp-container
Connect to MySQL in container	docker exec -it mysql-container mysql -u root -p
List MySQL databases	SHOW DATABASES;
Use your database	USE studentdb;
See tables	SHOW TABLES;
View records from table	SELECT * FROM student;
Cleanup all containers	docker-compose down -v

📦 Build/Run Flow Summary:
bash
Copy
Edit
# 1. Create Dockerfile and docker-compose.yml in project root
# 2. Open terminal in root directory

# 3. Run all services
docker-compose up --build

# 4. Check logs
docker logs mysql-container
docker logs studentapp-container

# 5. Check containers
docker ps

# 6. Connect to MySQL DB in container
docker exec -it mysql-container mysql -u root -p
# password: Gaurav@9421

# 7. To shut down
docker-compose down