# Alcanfores · Sistema de reservas de canchas

Proyecto final del curso **Desarrollo Web Integrado** (UTP, 2026). Sistema web para reservar las canchas del
Complejo Deportivo Los Alcanfores (Santa Clara, Ate) y validar los pagos digitales, con un asistente de IA
(«Canchita») que atiende por WhatsApp y por la web.

- **Sitio en producción:** https://alcanfores.dbltech.tech (panel: `/admin/login`)
- **Estado de los servicios:** https://alcanfores.dbltech.tech/api/estado
- **Informe:** `INFORME_DESARROLLO_WEB_FINAL.pdf` (entregado aparte); fuente en `docs/informe/construir_informe.py`

## Arquitectura

| Carpeta | Contenido |
|---|---|
| `backend/` | Microservicios Spring Boot 3.5 (Java 17, Maven multimódulo): `comun` (librería), `discovery-server` (Eureka), `api-gateway`, `auth-service`, `catalogo-service`, `reservas-service`, `pagos-service`, `notificaciones-service`. MySQL con una base por servicio (Flyway) y eventos por RabbitMQ. |
| `frontend/` | SPA en React 18 + TypeScript + Vite + Tailwind: portal del cliente y panel de administración. |
| `asistente/` | Canchita: servicio Node.js 22 + TypeScript con el SDK de agentes de Anthropic (WhatsApp por Evolution API y chat web). |
| `deploy/` | Docker Compose de producción (11 contenedores), script de despliegue con rollback y configuración de nginx y Caddy. |
| `docs/` | Contratos (`SPEC*.md`), documentación por servicio, colección de Postman, prueba de punta a punta y generador del informe. |
| `.github/workflows/` | CI/CD: pruebas del back-end, del front-end y del asistente, y despliegue automático al VPS. |

## Ejecutar en local

Requisitos: JDK 17, Maven 3.9, Node 22, MySQL 8 (o MariaDB 10.4) y RabbitMQ.

```bash
# Back-end: compilar y probar todos los módulos
cd backend && mvn -B verify

# Front-end (proxy /api → gateway en http://localhost:8086)
cd frontend && npm ci && npm run dev        # http://localhost:5186

# Asistente (opcional; sin credencial responde un texto fijo)
cd asistente && npm ci && npm run build && npm start   # puerto 8096
```

Cada servicio se ejecuta con `java -jar backend/<modulo>/target/<modulo>-1.0.0.jar` (primero `discovery-server`,
luego los demás y al final `api-gateway`). Los usuarios de demostración y sus claves de desarrollo están en
`docs/SPEC.md` §2; las claves de producción no forman parte del repositorio.

Con Docker: copiar `deploy/.env.example` a `deploy/.env`, completar los valores y ejecutar
`docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d --build`.

## Pruebas

- `mvn -B verify` en `backend/`: 1019 pruebas JUnit 5 / Mockito con cobertura JaCoCo.
- `npm test` en `asistente/`: 76 pruebas Vitest con un modelo simulado.
- `npm run lint && npm run build` en `frontend/`.
- `python docs/pruebas/prueba_e2e.py http://localhost:8086`: prueba de punta a punta (89 comprobaciones).
- `docs/postman/Alcanfores.postman_collection.json`: colección de Postman con entornos local y de producción.

## Equipo

Chuco Ortega Jorge · Díaz Asto Dietri · Díaz Gutiérrez Luis Alonso · López Lapa Alessandro · Paucar Torrejón Ángel.
Docente: Franz Bruce Mendoza Arce.
