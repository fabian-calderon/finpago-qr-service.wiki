# Architecture Overview

## High-Level Design

Finpago QR Service sigue un modelo de microservicio desacoplado.

### Componentes:

- API Layer
- Business Logic Layer
- Data Access Layer
- External Integrations

## Azure Deployment

- App Service
- Azure SQL / Cosmos DB
- Azure Key Vault
- Azure Monitor

## Seguridad

- Secrets gestionados en Key Vault
- Variables protegidas en GitHub
- Branch protection activa
