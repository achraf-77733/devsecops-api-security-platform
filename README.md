# DevSecOps API Security Showcase

## Overview

This repository showcases the DevSecOps infrastructure and security pipeline developed as part of my final-year engineering project.

The objective of the project was to secure the lifecycle of a REST API by integrating security controls into a complete DevSecOps workflow.

The solution includes:

- CI/CD pipeline with GitHub Actions
- Static Application Security Testing (SAST)
- Software Composition Analysis (SCA)
- Containerization with Docker
- Deployment on Kubernetes using GitOps
- Dynamic Application Security Testing (DAST)
- Custom API penetration testing engine
- Automated security reports

---

## Architecture

The project is based on the following components:

- Spring Boot REST API
- GitHub Actions
- SonarQube
- Trivy
- Docker
- Kubernetes
- ArgoCD
- OWASP ZAP
- Custom Pentest Engine

Architecture diagrams are available in the `architecture/` directory.

---

## Repository Structure

```text
.
├── architecture/
├── dockerfiles/
├── kubernetes/
├── sample-workflows/
├── screenshots/
└── README.md
```

---

## Security Pipeline

The CI/CD pipeline integrates security checks at each stage:

```text
Code → Build → SCA → SAST → Docker → Kubernetes → DAST → Pentest Engine → Security Reports
```

---

## Screenshots

The `screenshots/` directory contains:

- GitHub Actions pipeline execution
- SonarQube reports
- Trivy scans
- Kubernetes deployment
- OWASP ZAP analysis
- Pentest engine reports

---

## Important Note

This repository is intended to showcase the DevSecOps infrastructure and automation pipeline developed during the project.

The source code of the business application and sensitive configuration files are intentionally excluded.

---

## Author

**Achraf Bouaouich**

Computer Engineering Graduate

Specialization: Cloud, DevSecOps and Cybersecurity
