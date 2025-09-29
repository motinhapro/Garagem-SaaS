FROM maven:3.9-eclipse-temurin-17-alpine

WORKDIR /app

# Install bash for better shell support
RUN apk add --no-cache bash

# Copy Maven wrapper and source code
COPY pom.xml .
COPY mvnw .
COPY .mvn .mvn
COPY src ./src

# Make mvnw executable and download dependencies
RUN chmod +x mvnw && ./mvnw dependency:go-offline -B

EXPOSE 8080
EXPOSE 5005

# Use spring-boot-devtools for hot reload
CMD ["./mvnw", "spring-boot:run", "-Dspring-boot.run.jvmArguments=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"]