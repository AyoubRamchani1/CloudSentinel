# CloudSentinel
A cloud-native security monitoring platform combining MERN, Machine Learning, Cybersecurity and AWS to detect suspicious activities and analyze security events.

# CloudSentinel
### Intelligent Cloud-Native Security Monitoring and Threat Detection Platform

<p align="center">
  <img src="https://img.shields.io/badge/Status-In%20Progress-orange?style=for-the-badge" alt="Status"/>
  <img src="https://img.shields.io/badge/Architecture-MERN-blue?style=for-the-badge" alt="Architecture"/>
  <img src="https://img.shields.io/badge/Focus-Cybersecurity-red?style=for-the-badge" alt="Cybersecurity"/>
  <img src="https://img.shields.io/badge/Cloud-AWS-orange?style=for-the-badge" alt="AWS"/>
</p>

## Overview

CloudSentinel is a personal project focused on developing an intelligent, cloud-native security monitoring and threat detection platform.

The platform aims to collect, centralize, and analyze security events to identify suspicious activities, detect potential cyber threats, and support security incident management.

By combining the MERN stack, cybersecurity mechanisms, artificial intelligence, machine learning, and cloud computing, CloudSentinel aims to provide a centralized environment for monitoring and analyzing security events.

**Current Status:** Under active development.

## Project Objectives

The main objectives of CloudSentinel are to:

- Design and develop a secure and scalable web application.
- Collect and centralize security-related events.
- Identify suspicious activities and potential threats.
- Implement rule-based threat detection mechanisms.
- Explore machine learning techniques for anomaly detection.
- Provide a centralized security monitoring dashboard.
- Integrate cloud computing and DevOps technologies.
- Apply cybersecurity best practices throughout the system.

## Planned Features

### 1. Authentication and Access Control

- Secure user authentication.
- Role-Based Access Control (RBAC).
- Multi-Factor Authentication (MFA).
- Secure session management.
- User and permission management.

### 2. Security Event Collection

- Security event collection and processing.
- Centralized event storage.
- Event classification and filtering.
- Monitoring of security-related activities.

### 3. Threat Detection Engine

- Rule-based threat detection.
- Identification of suspicious behavior.
- Detection of abnormal activities.
- Threat classification and risk assessment.
- Security alert generation.

### 4. Artificial Intelligence and Machine Learning

- Machine learning-based anomaly detection.
- Security event classification.
- Analysis of suspicious patterns.
- Model evaluation using precision, recall, and F1-score.
- Explainable AI for interpreting detection results.

### 5. Security Dashboard

- Centralized security monitoring.
- Security event visualization.
- Alert and incident management.
- Statistical reports and analytics.
- Monitoring of detected threats.

### 6. Cloud and DevOps

- Docker containerization.
- Kubernetes orchestration.
- AWS cloud integration.
- CI/CD automation with GitHub Actions.
- Infrastructure and application monitoring.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| AI / Machine Learning | Python, Scikit-learn, FastAPI |
| Containerization | Docker, Docker Compose |
| Orchestration | Kubernetes |
| Cloud Computing | Amazon Web Services (AWS) |
| DevOps | Git, GitHub Actions |
| Security | JWT, MFA, RBAC, API Security |

*Note: The technologies listed above represent the planned technology stack and will be integrated progressively.*

## System Architecture

CloudSentinel is designed around a modular architecture composed of the following components:

| Component | Responsibility |
|---|---|
| Frontend | Security monitoring interface and dashboard |
| Backend API | Business logic, authentication, and API management |
| Database | Storage of users, events, alerts, and incidents |
| AI Engine | Anomaly detection and security event analysis |
| Event Collector | Collection and processing of security events |
| Infrastructure | Containerization, orchestration, and cloud deployment |

The architecture will evolve throughout the development process.

## Project Structure

```text
CloudSentinel/
│
├── frontend/
├── backend/
├── ai-engine/
├── collector/
│
├── infrastructure/
│   ├── docker/
│   └── kubernetes/
│
├── terraform/
├── docs/
│   ├── architecture/
│   ├── diagrams/
│   └── specifications/
│
├── scripts/
├── .github/
│   └── workflows/
│
├── .env.example
├── .gitignore
├── README.md
├── SECURITY.md
└── LICENSE
```

## Development Roadmap

- [ ] Requirements analysis and project specifications.
- [ ] System architecture design.
- [ ] Database modeling.
- [ ] Development environment configuration.
- [ ] MERN application initialization.
- [ ] Authentication and authorization.
- [ ] Security dashboard development.
- [ ] Security event collection.
- [ ] Rule-based threat detection.
- [ ] Machine learning anomaly detection.
- [ ] Alert and incident management.
- [ ] Docker integration.
- [ ] Kubernetes deployment.
- [ ] AWS cloud integration.
- [ ] CI/CD pipeline implementation.
- [ ] Testing, evaluation, and documentation.

## Security Considerations

Security is a fundamental aspect of CloudSentinel.

The project aims to incorporate:

- Secure authentication and authorization.
- Input validation and sanitization.
- Protection against common web vulnerabilities.
- Secure API design.
- Audit logging and activity monitoring.
- Secure configuration and secret management.
- Container security practices.
- Access control and data protection.

## Project Documentation

Technical documentation, system architecture diagrams, database models, and implementation details will be progressively added to the `docs/` directory.

## Author

**Ayoub Ramchani**

Computer Science Student  
Software Engineering and Information Systems

GitHub: [@AyoubRamchani1](https://github.com/AyoubRamchani1)

Project Repository: [CloudSentinel](https://github.com/AyoubRamchani1/CloudSentinel)

## License

This project is intended to be released under the MIT License.
