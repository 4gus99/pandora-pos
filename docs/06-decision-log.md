# Decision Log — Pandora POS

Este archivo registra decisiones importantes del proyecto.

## 2026-04-28 — Inicio del proyecto Pandora POS

Decisión:

Crear Pandora POS desde cero como POS + ERP escalable para pequeños comercios argentinos.

Motivo:

El objetivo es conseguir pequeños clientes reales primero, antes de construir un ERP gigante.

Alcance inicial:

- POS.
- Caja.
- Productos.
- Clientes.
- Gastos.
- Reportes.
- Exportación para contador.

Fuera de alcance inicial:

- Facturación electrónica real.
- ARCA producción.
- Multi-sucursal avanzada.
- IA avanzada.
- Microservicios.

## 2026-04-28 — Modelo de trabajo con agentes

Decisión:

Usar Claude como planner/arquitecto y Codex como ejecutor de código.

Motivo:

Separar pensamiento estratégico de ejecución técnica para reducir errores y mantener orden.

Flujo:

1. Claude planifica.
2. Claude crea tareas.
3. Codex implementa.
4. Claude revisa.
5. El usuario aprueba.
