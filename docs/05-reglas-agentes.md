# Reglas de Trabajo con Claude y Codex

## Modelo de trabajo

Claude planifica.
Codex implementa.
El usuario aprueba.

## Flujo obligatorio

1. El usuario define objetivo.
2. Claude analiza y crea especificación.
3. Claude divide en tareas chicas.
4. Codex implementa una tarea por vez.
5. Codex corre validaciones.
6. Claude revisa resultado.
7. El usuario aprueba merge.

## Claude

Claude puede:

- Crear planes.
- Crear documentos.
- Crear tasks.
- Revisar PRs.
- Detectar riesgos.
- Proponer arquitectura.

Claude no debe:

- Mezclar muchas features.
- Reescribir el proyecto entero.
- Tocar código sin especificación.
- Cambiar decisiones base sin documentar.

## Codex

Codex puede:

- Crear código.
- Modificar archivos.
- Ejecutar comandos.
- Corregir bugs.
- Crear PRs.

Codex no debe:

- Cambiar la visión del producto.
- Cambiar arquitectura sin permiso.
- Modificar módulos fuera del task.
- Hacer refactors masivos sin autorización.

## Tamaño máximo de tareas

Una tarea ideal debe poder completarse en un PR chico.

Ejemplos buenos:

- Crear layout base.
- Crear CRUD productos.
- Crear endpoint de clientes.
- Crear pantalla de caja.
- Agregar filtro por fecha.

Ejemplos malos:

- Crear todo el POS.
- Crear todo el ERP.
- Refactorizar toda la app.
- Implementar contabilidad completa.

## Criterio de aceptación

Cada tarea debe indicar:

- Qué debe funcionar.
- Qué comandos se deben correr.
- Qué pantallas deben verse.
- Qué errores no deben aparecer.
- Qué archivos pueden tocarse.
