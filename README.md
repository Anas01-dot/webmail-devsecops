# Integrated DevSecOps Webmail Platform

## 1. Project Overview

This project aims to design and implement an integrated platform combining application security, DevSecOps automation, infrastructure monitoring, and user experience monitoring.

Roundcube is used as the target webmail application and Docker Compose manages the initial application environment.

## 2. Project Objectives

- Automate application security checks in a CI/CD pipeline.
- Integrate Static Application Security Testing (SAST).
- Detect vulnerable dependencies using Software Composition Analysis (SCA).
- Detect exposed secrets.
- Perform Dynamic Application Security Testing (DAST).
- Monitor infrastructure and application performance.
- Visualize metrics and logs through dashboards.
- Configure alerts for security and performance anomalies.

## 3. Current Architecture

The initial environment consists of:

- **Roundcube:** Webmail application.
- **MariaDB:** Application database.
- **Docker Compose:** Container orchestration.

## 4. Planned Technologies

| Category | Technology |
|---|---|
| Webmail | Roundcube |
| Database | MariaDB |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| SAST | Semgrep |
| SCA | Trivy |
| Secret Scanning | Gitleaks |
| DAST | OWASP ZAP |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Load Testing | k6 |

## 5. Project Structure

```text
webmail-devsecops/
├── app/
├── docker/
├── security/
├── monitoring/
├── docs/
├── compose.yaml
├── README.md
└── .gitignore
```

## 6. Project Status

- [x] Initial Git repository
- [x] Docker environment
- [x] Roundcube container
- [x] MariaDB container
- [ ] CI/CD pipeline
- [ ] SAST, SCA and secret scanning
- [ ] DAST integration
- [ ] Monitoring and dashboards
- [ ] Load testing
- [ ] Documentation and final demonstration

## 7. Execution

Start the application:

```bash
docker compose up -d
```

Access Roundcube:

http://localhost:8080

Stop the application:

```bash
docker compose down
```

## 8. Project Goal

Build a unified DevSecOps platform that integrates automated security testing and continuous monitoring throughout the application lifecycle.
