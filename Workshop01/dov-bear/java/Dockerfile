# Build stage
FROM maven:3.8-openjdk-17 AS builder

WORKDIR /app

# Copy Maven files for dependency resolution
COPY pom.xml .
COPY mvnw .
COPY mvnw.cmd .
COPY .mvn .mvn

# Download dependencies (cached layer)
RUN mvn dependency:go-offline -B

# Copy source code
COPY src ./src

# Build the application
RUN mvn package -DskipTests

# Runtime stage
FROM openjdk:17-slim

WORKDIR /app

# Copy the JAR file from builder stage
COPY --from=builder /app/target/*.jar app.jar

# Expose the application port
EXPOSE 3000

# Set environment variables (optional defaults)
ENV PORT=3000
ENV INSTANCE_NAME=""
ENV INSTANCE_HASH=""

# Run the application
ENTRYPOINT ["java", "-jar", "app.jar"]
