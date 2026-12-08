# AGENTS.md — 05-chat-app

Servidor de chat (directo y grupal) con Bun, Prisma/PostgreSQL y JWT.

## Stack

- Bun
- TypeScript
- Prisma 7.7.0
- PostgreSQL (pg) 8.20.0
- Zod 4.2.1

## Comandos

Gestor de paquetes: `bun`.

| Comando | Ejecuta |
|---|---|
| `bun run start` | `bun src/index.ts` |
| `bun run dev` | `bun --hot src/index.ts` |
| `bun run seed` | `bun seed/index.ts` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/server.ts` | HTTP + WebSocket |
| `src/handlers/` | Mensajes directos, grupales, usuarios conectados, errores |
| `src/handlers-rest/` | Endpoints HTTP |
| `src/services/ · src/store/` | Lógica y usuarios conectados |
| `src/prisma/db.ts` | Cliente Prisma |
| `prisma/` | Esquema y migraciones (User, Group, GroupMessage, DirectMessage) |
| `seed/` | Datos de prueba |

## Arquitectura

- Autenticación con JWT (`jose`) antes de aceptar la conexión.
- Mensajes validados con Zod, persistidos con Prisma y difundidos.

## Convenciones

- Cambios de modelo: editar `schema.prisma` y crear migración.

## Precauciones

- No hay docker-compose: `DATABASE_URL` debe apuntar a un PostgreSQL existente.
- Variables de entorno: `PORT`, `DEFAULT_CHANNEL`, `DATABASE_URL`, `JWT_SECRET`. No versionar valores reales.

Más detalle en [README.md](./README.md).
