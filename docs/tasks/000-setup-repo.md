# Task 000 — Setup inicial del repositorio

## Objetivo

Crear la base técnica inicial del proyecto Pandora POS.

Esta tarea NO debe implementar módulos de negocio.

## Contexto

Pandora POS será una aplicación POS + ERP escalable para pequeños comercios argentinos.

El proyecto empieza como un POS sólido para ventas, caja, productos, clientes, gastos y reportes.

## Alcance

La tarea debe preparar la estructura inicial del repositorio y las herramientas base.

## Fuera de alcance

No implementar todavía:

- Login.
- Dashboard.
- Ventas.
- Caja.
- Productos.
- Clientes.
- Gastos.
- Reportes.
- Base de datos real.
- Integraciones.
- Webhooks.
- IA.

## Requisitos técnicos esperados

La implementación futura debería preparar una base con:

- Next.js.
- TypeScript.
- Tailwind CSS.
- shadcn/ui.
- Estructura clara de carpetas.
- Scripts básicos.
- Configuración inicial de lint/build.

## Archivos que puede tocar

- package.json
- README.md
- AGENTS.md
- CLAUDE.md
- docs/
- archivos de configuración generados por el framework
- app/ o src/ según estructura elegida

## Archivos que NO debe tocar

No aplica todavía, porque el proyecto no tiene código productivo.

## Criterios de aceptación

La tarea se considera completa si:

1. El proyecto instala dependencias correctamente.
2. El servidor de desarrollo inicia.
3. El build corre sin errores.
4. Existe una pantalla inicial simple.
5. No hay módulos de negocio implementados todavía.
6. La estructura queda preparada para crecer por módulos.

## Comandos de verificación esperados

- npm install
- npm run dev
- npm run build
- npm run lint, si existe

## Resultado esperado

Codex debe entregar:

1. Resumen de archivos creados.
2. Comandos ejecutados.
3. Resultado de build.
4. Riesgos o pendientes.
5. Próximo paso sugerido.
