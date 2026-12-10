# ERP — Inventory management and rule-based forecasting

Aplicación full stack demostrativa para administrar productos, stock y recomendaciones de reabastecimiento. La predicción utiliza reglas deterministas, no machine learning.

## Stack

Java 21 · Spring Boot 3.4.1 · Spring Security · JWT · PostgreSQL · Angular 21 · Docker Compose.

## Arquitectura

```mermaid
flowchart LR
  U[Angular] -->|REST y JWT| A[Spring Boot]
  A --> S[Spring Security]
  A --> P[JPA / Hibernate]
  P --> D[(PostgreSQL)]
```

## Ejecución local

Con Docker y Compose, copia `backend/.env.example` a `backend/.env`, configura credenciales propias y un secreto JWT aleatorio. No publiques el archivo .env.

```bash
cd backend
docker compose up --build
curl http://localhost:8081/api/health
```

En otra terminal, instala las dependencias del frontend con una versión compatible de Node.js (el proyecto documenta Node 22):

```bash
cd frontend
npm install
npm start
```

Abre http://localhost:4200.

## API

| Método | Ruta | Acceso |
|---|---|---|
| GET | /api/health | Público |
| POST | /api/auth/register | Público |
| POST | /api/auth/login | Público |
| GET | /api/auth/me | JWT |
| GET | /api/products | JWT |
| POST | /api/products | ADMIN |
| PATCH | /api/products/{id}/stock | ADMIN |
| DELETE | /api/products/{id} | ADMIN |
| POST | /api/predictions/product/{productId} | JWT |
| GET | /api/predictions | JWT |

## Demostración

Registra una cuenta de prueba, inicia sesión, consulta productos y genera una recomendación de inventario. La lógica compara el stock con su mínimo y calcula meses estimados mediante stock actual dividido por demanda mensual.

## Despliegue y limitaciones

El repositorio incluye `backend/Dockerfile`, `backend/docker-compose.yml` y `backend/docker-compose.prod.yml`. El frontend está pensado para ejecución local en la configuración documentada. Para cualquier despliegue externo, configura secretos propios, TLS, permisos mínimos, CORS restringido y acceso privado a PostgreSQL. No se ha validado un despliegue activo en esta revisión.

Proyecto demostrativo, no sistema de producción certificado.
