FROM eclipse-temurin:17-jdk-alpine

# Security setup
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring

WORKDIR /app

# Sirf bani hui JAR file ko copy karein
COPY target/*.jar app.jar

EXPOSE 8080

# Simple command jo JAR ko run karegi
ENTRYPOINT ["java", "-jar", "app.jar"]
