# Arquitectura Técnica — Pandora POS

## Principio general

Pandora POS debe empezar como un monolito modular escalable.

No se usarán microservicios al inicio.

La prioridad es construir un MVP vendible, mantenible y fácil de entender.

## Stack inicial recomendado

### Frontend

- Next.js
- TypeScript
- Tailwind CSS
- shadcn/ui
- TanStack Query o Zustand según necesidad
- React Hook Form
- Zod

### Backend

- Node.js
- Fastify o NestJS
- TypeScript
- PostgreSQL
- Prisma o Drizzle

### Infraestructura inicial

- Frontend en Vercel
- Backend en Railway, Render o Fly.io
- Base de datos PostgreSQL en Neon o Supabase
- Archivos en almacenamiento S3 compatible más adelante

## Estructura esperada futura

apps/
- web
- api

packages/
- ui
- database
- config
- shared-types

docs/
- documentación del producto
- arquitectura
- tareas para agentes

## Principios técnicos

1. Código simple antes que arquitectura excesiva.
2. Tipado fuerte con TypeScript.
3. Validaciones compartidas con Zod.
4. Módulos separados por dominio.
5. Base de datos relacional.
6. Auditoría básica desde el inicio.
7. Preparar webhooks desde etapas tempranas.
8. No acoplar el POS a un solo rubro.
9. Permitir verticales por rubro más adelante.
10. Evitar dependencias innecesarias.

## Dominios principales

- Auth
- Comercios
- Usuarios
- Productos
- Stock
- Ventas
- Pagos
- Caja
- Clientes
- Gastos
- Reportes
- Integraciones
- Webhooks
- Configuración

## Decisión inicial

Primero se construye el núcleo POS.

Luego se expande a ERP.
