# java-fawkes-path

Java/Spring Boot golden path - proves the build, scan, sign, push, and GitOps pipeline for JVM services (fawkes#2032)

## Overview

This is a Spring Boot microservice following the Fawkes Golden Path. It includes:

- ✅ REST API with health and info endpoints
- ✅ Prometheus metrics via Spring Actuator
- ✅ Docker containerization
- ✅ Kubernetes manifests
- ✅ CI/CD pipeline via Jenkins
- ✅ Unit tests and BDD tests with Cucumber
- ✅ Security scanning with SonarQube and Trivy

## Prerequisites

- Java 21 LTS
- Maven 3.9+
- Docker
- kubectl (for deployment)

## Local Development

### Build

```bash
# Using Maven wrapper
./mvnw clean install

# Or with system Maven
mvn clean install
```

### Run

```bash
# Run locally
./mvnw spring-boot:run

# Or run the JAR
java -jar target/java-fawkes-path-0.1.0-SNAPSHOT.jar
```

The service will start on `http://localhost:8080`

### Test

```bash
# Run unit tests
./mvnw test

# Run BDD tests
./mvnw verify

# Run all tests with coverage
./mvnw clean verify
```

## API Endpoints

- `GET /api/health` - Health check endpoint
- `GET /api/info` - Service information
- `GET /actuator/health` - Spring Actuator health
- `GET /actuator/prometheus` - Prometheus metrics

## Container Image

The Fawkes golden path builds the image with Cloud Native Buildpacks (Paketo), so the repo has no Dockerfile.
Paketo's Maven and Spring Boot buildpacks build and start the jar on Java 21. The image carries a JDK because
`Application.main` attaches the OpenTelemetry Java agent with runtime-attach, which needs one.

### Build Image

```bash
pack build java-fawkes-path:dev \
  --builder paketobuildpacks/ubuntu-noble-builder:0.0.250 \
  --env BP_JVM_VERSION=21 \
  --env BP_JVM_TYPE=JDK
```

### Run Container

```bash
docker run -p 8080:8080 java-fawkes-path:dev
```

## Deployment

This service is deployed via GitOps using ArgoCD.

### Deploy to Kubernetes

```bash
# Apply manifests
kubectl apply -f k8s/

# Check deployment status
kubectl get deployment java-fawkes-path
kubectl get pods -l app=java-fawkes-path
```

### ArgoCD

```bash
# Sync with ArgoCD
argocd app sync java-fawkes-path

# Check status
argocd app get java-fawkes-path
```

## Monitoring

- **Metrics**: https://grafana.fawkes.idp/d/java-fawkes-path
- **Logs**: https://opensearch.fawkes.idp
- **Traces**: https://grafana.fawkes.idp/explore?ds=tempo
- **Health**: https://java-fawkes-path.fawkes.idp/actuator/health

## CI/CD Pipeline

GitHub Actions builds and tests with Maven on every pull request. The Fawkes Tekton golden path runs on every
commit to `main`:

1. **Test**: Run unit and BDD tests with Maven
2. **Scan**: SonarQube SAST and a secrets scan
3. **Package**: Build the image with Cloud Native Buildpacks
4. **Publish**: Push to ghcr.io, scan it with Trivy, sign it and attach an SBOM
5. **Deploy**: Update the image tag in java-fawkes-path-gitops

## Project Structure

```
.
├── src/
│   ├── main/
│   │   ├── java/com/fawkes/app/
│   │   │   ├── Application.java
│   │   │   └── controller/
│   │   │       └── HealthController.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       ├── java/com/fawkes/app/
│       │   ├── controller/
│       │   │   └── HealthControllerTest.java
│       │   └── bdd/
│       │       ├── RunCucumberTest.java
│       │       └── HealthStepDefinitions.java
│       └── resources/
│           └── features/
│               └── health.feature
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── Jenkinsfile
├── pom.xml
└── catalog-info.yaml
```

## Support

- **Mattermost**: #platform-support
- **Documentation**: https://fawkes.idp/docs
- **Issues**: https://github.com/paruff/fawkes/issues
