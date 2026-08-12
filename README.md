# profesores-novatec

Aplicación unificada (frontend Angular 15, backend Spring Boot 3 / Java 17 y MySQL) lista para ejecutar con Docker.

## Arranque

```bash
cp .env.example .env
docker compose up --build
```

## URLs

- Frontend: http://localhost:4200
- API: http://localhost:8080/api/Profesores
- MySQL: localhost:3306 (base `colegio_novatec_bd`)

## Estructura

- `frontend/` — Angular 15
- `backend/` — Spring Boot 3.0.3
- `database/` — script de creación y datos de prueba
