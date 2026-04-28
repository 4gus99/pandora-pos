# Instrucciones para agentes de código

Este archivo aplica a Codex y otros agentes ejecutores.

## Rol del agente

El agente de código implementa tareas concretas ya definidas en docs/tasks/.

No debe rediseñar el producto completo ni modificar áreas fuera del alcance de la tarea.

## Reglas generales

1. Trabajar una tarea por vez.
2. Leer README.md, CLAUDE.md y este archivo antes de modificar código.
3. Leer el task correspondiente en docs/tasks/.
4. Respetar archivos permitidos y archivos prohibidos.
5. No tocar main directamente.
6. Crear una rama por tarea.
7. Hacer cambios mínimos y coherentes.
8. Correr build, lint y tests si existen.
9. No dejar console.log.
10. No dejar código comentado innecesario.
11. No inventar features fuera del alcance.
12. Si hay ambigüedad, dejar nota en el PR.

## Formato de ramas

Usar:

- feature/000-setup-repo
- feature/001-auth-base
- feature/002-productos-crud

## Formato de commits

Usar mensajes claros:

- feat: setup inicial del monorepo
- feat: agregar CRUD de productos
- fix: corregir validación de caja
- docs: actualizar roadmap

## Comandos esperados

Cuando existan, ejecutar:

- npm run lint
- npm run build
- npm test

## Resultado esperado

Cada tarea debe entregar:

1. Código implementado.
2. Resumen de cambios.
3. Archivos modificados.
4. Comandos ejecutados.
5. Resultado de tests/build.
6. Riesgos o pendientes.
