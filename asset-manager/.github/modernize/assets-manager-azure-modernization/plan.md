# Assets Manager — Azure Modernization Plan

## Technical Framework

| Attribute | Value |
|---|---|
| Project | assets-manager-parent (multi-module: `web/`, `worker/`) |
| Language | Java |
| Current runtime | Java 8 |
| Current frameworks | Spring Boot 2.x (javax.*), Spring Framework, Spring AMQP |
| Build tool | Maven (`pom.xml`, `mvnw`) |
| Target runtime | Java 25 |
| Target frameworks | Spring Boot 4.x / Spring Framework 7.x, Jakarta EE (jakarta.*) |
| Target hosting | Azure Container Apps / AKS (containerized) |
| Source assessment | `report-20260622094217` |

## Overview

This plan modernizes the Assets Manager application and migrates its AWS / local dependencies to Azure-native services. Work is organized into four phases that respect task dependencies:

1. **Phase 1 — Runtime & Framework Upgrade** — Bring the project to a supported, modern runtime and framework baseline. This is a prerequisite for every downstream migration.
2. **Phase 2 — Azure Service Migration (Transform)** — Replace AWS, RabbitMQ, password-based, and local-resource dependencies with Azure-native equivalents using Managed Identity.
3. **Phase 3 — Security** — Remediate dependency CVEs and selected CWE weaknesses across the modernized code.
4. **Phase 4 — Containerization** — Package the web and worker modules for container hosting on Azure.

### Note on upgrade consolidation

The assessment surfaced five upgrade-related categories — **Java Version Upgrade**, **Spring Framework Upgrade**, **Spring Boot Upgrade**, **Jakarta Persistence Migration**, and **Deprecated APIs**. Per the Java upgrade guideline (no redundant sub-tasks), these are hierarchical: a Spring Boot major upgrade already includes the Spring Framework upgrade, the Jakarta EE (javax → jakarta) namespace migration, the JDK upgrade, and the associated deprecated-API remediation. They are therefore consolidated into a **single incremental upgrade task** (`001-upgrade-java-springboot`) that the upgrade agent executes through supported intermediate versions (8 → 11 → 17 → 21 → 25).

### Note on containerization

No deployment task was selected, so the **Containerization** task is retained as the final readiness step. The project is a multi-module application; the `web/` and `worker/` modules each require their own Dockerfile.

## Migration Impact Summary

| # | Task | Type | Azure Target | Knowledge Base (kbId) |
|---|---|---|---|---|
| 001 | Upgrade Java & Spring Boot | upgrade | Java 25 / Spring Boot 4.x | — (handled by upgrade agent) |
| 002 | AWS S3 → Azure Blob Storage | transform | Azure Blob Storage | `s3-to-azure-blob-storage` |
| 003 | RabbitMQ (AMQP) → Azure Service Bus | transform | Azure Service Bus | `amqp-rabbitmq-servicebus` |
| 004 | PostgreSQL → Managed Identity | transform | Azure Database for PostgreSQL | `mi-postgresql` |
| 005 | Plaintext credentials → Key Vault | transform | Azure Key Vault | `plaintext-credential-to-azure-keyvault` |
| 006 | Local files → mounted Azure Storage | transform | Azure Files (mounted) | `local-files-to-mounted-azure-storage` |
| 007 | AWS region config → Azure region config | transform | Azure region configuration | — |
| 008 | Local resource (localhost) → Azure | transform | Azure-hosted endpoints | — |
| 009 | Remove hardcoded credentials | transform | Secure config / Key Vault | — |
| 010 | CVE + CWE remediation | security | — | — |
| 011 | Containerize web & worker | containerization | Container images | `containerization-copilot-agent` |

## Execution Order & Dependencies

```mermaid
flowchart TD
    T001["001 Upgrade Java & Spring Boot"]
    T002["002 S3 → Blob Storage"]
    T003["003 RabbitMQ → Service Bus"]
    T004["004 PostgreSQL → Managed Identity"]
    T005["005 Credentials → Key Vault"]
    T006["006 Local files → Azure Files"]
    T007["007 Region config → Azure"]
    T008["008 Local resource → Azure"]
    T009["009 Remove hardcoded credentials"]
    T010["010 CVE + CWE remediation"]
    T011["011 Containerization"]

    T001 --> T002
    T001 --> T003
    T001 --> T004
    T001 --> T005
    T001 --> T006
    T001 --> T007
    T001 --> T008
    T001 --> T009
    T002 --> T010
    T003 --> T010
    T004 --> T010
    T005 --> T010
    T006 --> T010
    T007 --> T010
    T008 --> T010
    T009 --> T010
    T010 --> T011
```

## Success Criteria

- The project builds successfully after each task (`passBuild`).
- All existing unit tests pass after each task (`passUnitTests`); transform tasks generate new unit tests for the Azure integrations.
- All Azure authentication uses Managed Identity (passwordless) where supported.
- No known high-severity CVEs remain in dependencies, and the selected CWE weaknesses are remediated.
- The `web/` and `worker/` modules build as container images.

## Detailed Tasks

Task-level details (requirements, dependencies, skills, knowledge bases, and success criteria) are defined in [.metadata/tasks.json](.metadata/tasks.json).
