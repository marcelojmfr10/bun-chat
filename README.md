## WebSocket Server - Chat App

### Ejecutar en dev

1. Clonar proyecto
2. Ejecutar `bun install`
3. Crear `.env` basado en `.env.template`
4. Ejecutar `bun run dev`
5. Ejectuar `bun seed` para llenar la base de datos con datos de prueba

### Probar en el navegador

1. Abrir el archivo `http://localhost:3200` en el navegador
2. En la consola crear el mensaje así:

```javascript
const message = {
  type: "ALGUN_TIPO_DE_MENSAJE",
  payload: {
    id: "un-identificador-de-un-item",
  },
};
```

3. Usar el objeto `socket` para enviar el mensaje

```javascript
socket.send(JSON.stringify(message));
```

4. Ver el resultado en la consola del navegador

## Documentación

A continuación se enumeran los **tipos de mensajes** (`MessageType`) que el servidor WebSocket acepta, junto con el payload esperado para cada uno:

Ejemplo de mensaje:

```javascript
const message = {
  type: "ALGUN_TIPO_DE_MENSAJE",
  payload: {
    id: "un-identificador-de-un-item",
  },
};
```

<!-- docs:arquitectura -->

---

# Arquitectura del proyecto

## Stack

- Bun
- TypeScript
- Prisma 7.7.0
- PostgreSQL (pg) 8.20.0
- Zod 4.2.1

## Arquitectura

- Autenticación con JWT (`jose`) antes de aceptar la conexión.
- Mensajes validados con Zod, persistidos con Prisma y difundidos.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/server.ts` | HTTP + WebSocket |
| `src/handlers/` | Mensajes directos, grupales, usuarios conectados, errores |
| `src/handlers-rest/` | Endpoints HTTP |
| `src/services/ · src/store/` | Lógica y usuarios conectados |
| `src/prisma/db.ts` | Cliente Prisma |
| `prisma/` | Esquema y migraciones (User, Group, GroupMessage, DirectMessage) |
| `seed/` | Datos de prueba |

## Puesta en marcha

```bash
bun install
cp .env.template .env   # completar valores
bunx prisma migrate dev
bunx prisma generate
bun run seed
bun run dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `PORT`
- `DEFAULT_CHANNEL`
- `DATABASE_URL`
- `JWT_SECRET`

## Scripts

| Comando | Ejecuta |
|---|---|
| `bun run start` | `bun src/index.ts` |
| `bun run dev` | `bun --hot src/index.ts` |
| `bun run seed` | `bun seed/index.ts` |

## Notas

- No hay docker-compose: `DATABASE_URL` debe apuntar a un PostgreSQL existente.
