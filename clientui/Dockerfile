# syntax=docker/dockerfile:1

###############################################
# Build stage: compile and package the frontend
###############################################
FROM maven:3.9.9-eclipse-temurin-8 AS build

# Build context working directory
WORKDIR /app

# Copy only the Maven descriptor first to cache dependency resolution.
# This layer is reused until pom.xml changes.
COPY pom.xml ./

# Pre-fetch dependencies (cached layer). May warm cache for later builds.
RUN mvn -B -DskipTests dependency:go-offline || true

# Copy source after dependencies are cached
COPY src ./src

# Package the Spring Boot (Thymeleaf) application; tests run in CI, not image build
RUN mvn -B -DskipTests clean package


###############################################
# Runtime stage: minimal JRE-only image
###############################################
FROM eclipse-temurin:8-jre-alpine AS runtime

# Image metadata
LABEL service="clientui"

# Create a non-root user/group (least-privilege runtime).
RUN addgroup -S -g 1000 appgroup && adduser -S -u 1000 -G appgroup appuser

WORKDIR /app

# Copy only the built JAR from the build stage (small final image, no build tools).
# --chown avoids a separate chown layer and ensures non-root ownership.
COPY --from=build --chown=appuser:appgroup /app/target/*.jar app.jar

# Drop root privileges for runtime
USER appuser

# Runtime configuration via environment variables (no secrets baked in).
# SERVER_PORT: Tomcat listen port (Spring Boot binds to this).
# MICROSERVICE_*_URL: Feign clients read these properties to reach backends
# on the Docker network (defaults point to localhost for local dev).
ENV JAVA_OPTS="" \
    SERVER_PORT=8080 \
    MICROSERVICE_PRODUITS_URL=http://localhost:9001 \
    MICROSERVICE_COMMANDES_URL=http://localhost:9002 \
    MICROSERVICE_PAIEMENT_URL=http://localhost:9003

# Document the HTTP port exposed by the UI
EXPOSE 8080

# exec form (via sh) so JAVA_OPTS expands and PID 1 receives signals for graceful shutdown
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -Dserver.port=${SERVER_PORT} -Dmicroservice-produits.url=${MICROSERVICE_PRODUITS_URL} -Dmicroservice-commandes.url=${MICROSERVICE_COMMANDES_URL} -Dmicroservice-paiement.url=${MICROSERVICE_PAIEMENT_URL} -jar /app/app.jar"]
