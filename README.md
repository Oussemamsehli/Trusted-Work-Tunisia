# TrustedWork Tunisia

Freelance platform for the Tunisian market, built as a team project during the 4th-year integrated project (PI) at ESPRIT. Clients find freelancers through verified profiles, skill authenticity scores, reviews and a trust score.

This repository contains the application code: Spring Boot services, two Angular apps and a small Python ML service.

## Architecture

| Module | Stack | What it does |
|---|---|---|
| `backend` | Spring Boot 3.2, Spring Security, JWT, MySQL | Users and authentication (JWT + Google OAuth), KYC / identity verification, suspensions, admin endpoints |
| `freelancer-profile-service` | Spring Boot 3.2, MySQL, OpenFeign, WebSocket, Swagger | Freelancer profiles, skills with authenticity score, endorsements, portfolio, certifications, regional ranking, skill-gap detection, notifications, exports |
| `review-service` | Spring Boot, Spring Security, JWT, MySQL, Swagger | Reviews, reclamations, trust score, badges and growth profile |
| `ml-service` | Python, Flask, scikit-learn | Sentiment analysis of reviews and trust-score prediction, exposed as a REST API |
| `frontoffice` | Angular | Public app for clients and freelancers |
| `backoffice` | Angular | Admin dashboard (users, KYC, profiles, rankings, skill gaps) |

The services were deployed on the team's hybrid Kubernetes cluster (OpenStack on-premise + Microsoft Azure). Deployment manifests are not part of this repository. Code quality was tracked with SonarQube.

## My part

- `freelancer-profile-service`: features, SonarQube analysis and fixes
- `backoffice`: admin features such as skill gaps, endorsements, regional rankings and user detail views
- Debugging across services: JWT role extraction, JSON circular references, CORS and Angular interceptors

## Run locally

Requirements: Java 17, Maven, Node.js, Python 3.10+, MySQL.

```bash
# Spring Boot services (each in its own terminal)
cd backend && ./mvnw spring-boot:run
cd freelancer-profile-service && ./mvnw spring-boot:run
cd review-service && ./mvnw spring-boot:run

# ML service
cd ml-service && pip install -r requirements.txt && python app.py

# Angular apps
cd frontoffice && npm install && npm start
cd backoffice && npm install && npm start
```

Database credentials and secrets are configured in each service's `application.properties` and should be provided through environment variables.

## Team

ESPRIT, 4th year, Cloud Engineering (ArcTIC). Team project.
