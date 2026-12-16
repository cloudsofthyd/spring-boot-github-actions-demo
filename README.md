# Spring Boot + GitHub Actions + Maven + Docker

Java 21 Spring Boot REST API with Maven tests and a GitHub Actions CI pipeline.

## Pipeline

On pushes and pull requests targeting `main`, the workflow installs Java 21 on `ubuntu-latest`, runs `mvn clean verify`, builds a Docker image, starts the container, checks `/actuator/health` and `/api/hello`, then removes the container.

## Run locally

Requirements: JDK 21, Maven 3.9+, Docker.

```bash
mvn clean verify
java -jar target/spring-boot-github-actions-demo-1.0.0.jar
```

Endpoints: `/`, `/api/hello`, `/actuator/health` on port 8080.

## Hosted runner note

The workflow runs and tests the container on a temporary GitHub-hosted runner. It does not provide persistent public hosting. For that, publish the image to GHCR or Docker Hub and deploy to a VM or Kubernetes cluster.