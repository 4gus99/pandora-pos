# Roadmap General — Pandora POS

## Fase 0 — Organización

Objetivo: preparar documentación, arquitectura y flujo de agentes.

Entregables:

- README.md
- CLAUDE.md
- AGENTS.md
- docs/00-producto-base.md
- docs/01-roadmap-general.md
- docs/02-arquitectura-tecnica.md
- docs/03-modulos-mvp.md
- docs/04-diseno-ui-ux.md
- docs/05-reglas-agentes.md
- docs/06-decision-log.md

## Fase 1 — Investigación

Objetivo: analizar sistemas POS/ERP existentes y definir referencias funcionales/visuales.

Referencias a estudiar:

- Odoo POS
- Square POS
- Shopify POS
- Lightspeed
- Loyverse
- Contabilium
- Xubio
- Tango
- Sistemas locales argentinos

## Fase 2 — Arquitectura técnica

Objetivo: definir stack inicial.

Propuesta inicial:

- Next.js
- TypeScript
- Tailwind CSS
- shadcn/ui
- Node.js
- PostgreSQL
- Prisma o Drizzle
- Auth
- Deploy frontend
- Deploy backend
- Base de datos cloud

## Fase 3 — Diseño UX/UI

Objetivo: diseñar pantallas principales.

Pantallas:

- Login
- Dashboard
- Nueva venta
- Caja
- Historial de ventas
- Productos
- Clientes
- Gastos
- Reportes
- Configuración

## Fase 4 — MVP técnico

Objetivo: construir el POS base.

Módulos:

- Auth
- Dashboard
- Productos
- Clientes
- Caja
- Ventas
- Gastos
- Reportes

## Fase 5 — Piloto

Objetivo: probar con comercios reales.

Comercios ideales:

1. Sedería / mercería.
2. Kiosco / despensa.
3. Rotisería.

## Fase 6 — Pre-contabilidad

Objetivo: reducir trabajo administrativo y contable.

Features:

- Reporte mensual para contador.
- Ventas por medio de pago.
- Gastos categorizados.
- Exportación Excel/PDF.
- Resumen fiscal preliminar.

## Fase 7 — Integraciones

Objetivo: conectar con servicios externos.

Integraciones futuras:

- Mercado Pago.
- WhatsApp.
- Email.
- Webhooks.
- ARCA.
- Facturación electrónica.
- Tienda online.
- Balanzas.
- Impresoras térmicas.

## Fase 8 — IA

Objetivo: automatizar tareas administrativas.

Features futuras:

- Clasificación automática de gastos.
- Detección de diferencias de caja.
- Recomendaciones de stock.
- Resumen mensual automático.
- Chat de consultas del negocio.
