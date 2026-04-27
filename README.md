# 🏥 Plateforme de Suivi des Patients Chroniques

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Message%20Broker-orange)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)
![License](https://img.shields.io/badge/License-MIT-yellow)

Plateforme **microservices** pour le suivi des patients atteints de maladies chroniques (diabète, hypertension, etc.), intégrant :

- Gestion des patients
- Collecte des données vitales (IoT/API)
- Détection d’anomalies (rules engine)
- Alertes (email)
- Reporting analytique

---

## 🧩 Architecture globale

            ┌──────────────────────────┐
            │ patient-profile-service  │ :8081
            │ (gestion patients)       │
            └────────────┬─────────────┘
                         │
                         ▼
            ┌──────────────────────────┐
            │   reporting-service      │ :8085
            │ (rapports JSON)          │
            └──────────────────────────┘


            ┌──────────────────────────┐
            │ vitals-ingestion-service │ :8082
            │ (API mesures vitales)    │
            └────────────┬─────────────┘
                         │
                         ▼
                     [RabbitMQ]
                 vitals.queue
                         │
                         ▼
            ┌──────────────────────────┐
            │   rules-engine-service   │ :8083
            │ (moteur de règles)       │
            └────────────┬─────────────┘
                         │
                         ▼
                     alert.queue
                         │
                         ▼
            ┌──────────────────────────┐
            │      alert-service       │ :8084
            │ (notifications email)    │
            └──────────────────────────┘


 +------------------+       +------------------+
 | postgres-patient |       | postgres-report  |
 +------------------+       +------------------+

---

## ⚙️ Stack technique

- **Backend** : Java 17, Spring Boot 3.x
- **Data** : PostgreSQL (Database per service)
- **Messaging** : RabbitMQ
- **Communication** :
  - REST (Feign)
  - Event-driven (RabbitMQ)
- **Résilience** : Resilience4j (circuit breaker)
- **Mapping** : MapStruct
- **Docs API** : Swagger / OpenAPI
- **Observabilité** : Spring Boot Actuator
- **Conteneurisation** : Docker & Docker Compose

---

## 🚀 Démarrage rapide (Docker)

```bash
docker-compose down -v
docker-compose up --build
```
