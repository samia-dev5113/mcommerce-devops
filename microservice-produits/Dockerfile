# syntax=docker/dockerfile:1

###############################################
# Build stage: compile and package the service
###############################################
FROM maven:3.9.9-eclipse-temurin-17 AS build

# Set working directory for the build
WORKDIR /app

# Copy project descriptor first to leverage Docker layer caching.
# Dependency resolution is cached unless pom.xml changes.
COPY pom.xml ./

# Pre-fetch dependencies (cached layer)
RUN mvn -B -DskipTests dependency:go-offline

# Copy application source (only after deps are cached)
COPY src ./src

# Build the Spring Boot fat JAR (tests skipped for image build; run tests in CI)
RUN mvn -B -DskipTests clean package


###############################################
# Runtime stage: minimal image with JRE only
###############################################
FROM eclipse-temurin:17-jre-jammy AS runtime

# Metadata
LABEL service="microservice-produits"

# Apply OS security updates to reduce base-image vulnerabilities
RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*

# Create a non-root user/group to follow least-privilege principle
RUN groupadd -g 1000 appgroup && useradd -u 1000 -g appgroup -m appuser

WORKDIR /app

# Copy only the built artifact from the build stage (keeps final image small).
# --chown ensures files are owned by the non-root user without an extra layer.
COPY --from=build --chown=appuser:appgroup /app/target/*.jar app.jar

# Drop privileges
USER 1000

# Configuration via environment variables (no secrets hardcoded).
# SERVER_PORT allows overriding the port at runtime; Spring Boot also accepts
# standard env vars like SPRING_DATASOURCE_URL, etc.
ENV JAVA_OPTS="" \
    SERVER_PORT=9001

# Document the service port
EXPOSE 9001

# Use exec form via sh to support JAVA_OPTS expansion while forwarding signals
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -Dserver.port=${SERVER_PORT} -jar /app/app.jar"]
