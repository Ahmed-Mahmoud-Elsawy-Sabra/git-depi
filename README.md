# Java CI/CD training lab

A small Spring Boot application used to practice CI/CD during DEPI. Original teaching application: [Hassan Eid's Java repository](https://github.com/Hassan-Eid-Hassan/java). The original history and pipeline examples are retained.

## Local build

Requires Java 11 and Maven.

```bash
mvn clean verify
docker build -t java-training-lab .
docker run --rm -p 8090:8090 java-training-lab
curl http://localhost:8090/persons/all
```

The app serves a sample person API at port 8090. The Dockerfile expects the Maven-built JAR in `target/`.

## Pipeline notes

- `Jenkinsfile` and `Jenkins-scripted` are training examples; the declarative pipeline uses a DEPI shared library, configured agents and credentials.
- `azure-pipelines.yml` is another training pipeline.
- These legacy examples reference external image namespaces and deployment repositories. Do not execute their publish/deploy stages without permission and configuration.
- The GitHub Actions verification workflow only runs Maven tests. It does not push images or deploy.

The Spring Boot and base-image versions are legacy; update and retest before using this outside a training lab.
