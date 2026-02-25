Welcome to the finpago-qr-service wiki!
# Finpago QR Service

Microservicio crítico de producción encargado del procesamiento de pagos QR en Colombia.

---

##  Descripción

`finpago-qr-service` es un microservicio desarrollado en Python que gestiona:

- Validación de pagos QR
- Autorización de transacciones
- Integración con backend financiero
- Registro y auditoría de eventos

Este servicio forma parte de la arquitectura central de Finpago.

---

##  Arquitectura

Arquitectura basada en:

- Python 3.x
- GitHub Actions (CI/CD)
- Azure (infraestructura)
- Base de datos gestionada en Azure
- Integración con Key Vault para secretos

### Flujo simplificado:

1. Cliente genera QR
2. Servicio recibe solicitud
3. Se valida estructura y firma
4. Se ejecuta lógica de autorización
5. Se registra transacción
6. Se responde al cliente

---

##  Modelo de desarrollo

Se utiliza GitFlow simplificado:

- `main` → Rama protegida
- `feature/*` → Nuevas funcionalidades
- `hotfix/*` → Correcciones urgentes

No se permite push directo a `main`.

Todos los cambios deben pasar por Pull Request.

---

## Seguridad

El repositorio implementa:

- Linting obligatorio
- Tests automatizados
- Análisis estático con Bandit
- Branch Protection Rules
- Revisión obligatoria antes de merge

El pipeline falla si:

- Tests fallan
- Vulnerabilidades críticas detectadas
- Revisión no aprobada

---

## CI/CD Pipeline

Cada Pull Request hacia `main` ejecuta:

1. Instalación de dependencias
2. Tests unitarios (pytest)
3. Linting (ruff / flake8)
4. Análisis de seguridad (Bandit)

Solo si todos los checks pasan se permite el merge.

---

