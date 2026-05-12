# CWE-259 Migration Plan — Use of Hard-coded Password

**Session ID**: cwe259-fix-20260512  
**Date**: 2026-05-12  
**Scenario**: Resolve CWE-259 (Use of Hard-coded Password) across all Java modules  

---

## Vulnerability Summary

CWE-259 occurs when a software hard-codes a password/credential in source code or configuration files, making it trivially discoverable and unmodifiable without recompilation or redeployment.

---

## Findings

| # | File | Location | Hard-coded Value | Variable to Use |
|---|------|----------|-----------------|-----------------|
| 1 | `asset-manager/worker/src/main/resources/application.properties` | line 12 | `guest` (RabbitMQ password) | `SPRING_RABBITMQ_PASSWORD` |
| 2 | `asset-manager/worker/src/main/resources/application.properties` | line 17 | `postgres` (DB password) | `SPRING_DATASOURCE_PASSWORD` |
| 3 | `asset-manager/web/src/main/resources/application.properties` | line 15 | `guest` (RabbitMQ password) | `SPRING_RABBITMQ_PASSWORD` |
| 4 | `asset-manager/web/src/main/resources/application.properties` | line 20 | `postgres` (DB password) | `SPRING_DATASOURCE_PASSWORD` |
| 5 | `todo-web-api-use-oracle-db/src/main/resources/application.yaml` | line 5 | `oracle` (Oracle DB password) | `SPRING_DATASOURCE_PASSWORD` |
| 6 | `jakarta-ee/student-web-app/liberty_config/server-docker.xml` | line 27 | `changeit` (mail session password) | `MAIL_PASSWORD` env var |
| 7 | `jakarta-ee/student-web-app/docker-compose.yml` | line 6 | `rootpassword` (MySQL root) | `MYSQL_ROOT_PASSWORD` env var |
| 8 | `jakarta-ee/student-web-app/docker-compose.yml` | line 9 | `studentpass` (MySQL user) | `MYSQL_PASSWORD` env var |
| 9 | `jakarta-ee/student-web-app/docker-compose.yml` | line 31 | `studentpass` (app DB password) | `DB_PASSWORD` env var |

---

## Remediation Strategy

### Spring Boot properties/yaml files
Replace hard-coded values with Spring property placeholders that read from environment variables:
- `spring.rabbitmq.password=guest` → `spring.rabbitmq.password=${SPRING_RABBITMQ_PASSWORD}`
- `spring.datasource.password=postgres` → `spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}`

A `.env.example` file is created in each module to document required variables.

### Open Liberty server-docker.xml
Replace `password="changeit"` with `password="${env.MAIL_PASSWORD}"` (Liberty variable substitution).

### docker-compose.yml
Replace literal values with Docker environment variable syntax `${VAR}` and create a `.env.example` file.

---

## Files to Change (dependency order)

1. `asset-manager/worker/src/main/resources/application.properties`
2. `asset-manager/web/src/main/resources/application.properties`
3. `todo-web-api-use-oracle-db/src/main/resources/application.yaml`
4. `jakarta-ee/student-web-app/liberty_config/server-docker.xml`
5. `jakarta-ee/student-web-app/docker-compose.yml`

Plus new `.env.example` files:
- `asset-manager/worker/.env.example`
- `asset-manager/web/.env.example`
- `todo-web-api-use-oracle-db/.env.example`
- `jakarta-ee/student-web-app/.env.example`
