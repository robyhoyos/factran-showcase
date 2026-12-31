# Fact-Ran · Punto de venta e inventario

Sistema de escritorio para un negocio pequeño: vender, controlar existencias y saber cómo va el día. Funciona sin internet y en pesos colombianos.

## Qué hace

| Módulo | Funciones |
|---|---|
| Ventas (POS) | Búsqueda de productos, cobro, transferencias, anulación y ventas recientes |
| Tiquetes | Vista previa, impresión en formato de 80 mm y PDF |
| Inventario | Productos, importación desde plantilla, comparación de existencias y reporte |
| Gastos | Registro y consulta de egresos |
| Reportes | Tablero, resumen del día y exportación |
| Administración | Roles de administrador y cajero, marca y logo del negocio, auditoría y respaldos |

## Arquitectura por capas

```mermaid
flowchart LR
  R[React + Vite] --> P[Preload] --> I[Canales IPC] --> C[Controladores] --> Re[Repositorios] --> DB[(SQLite)]
  C --> T[Tiquetes y PDF]
```

## Decisiones técnicas
- Controladores y repositorios separados para mantener el código ordenado.
- Contraseñas protegidas con scrypt y comparación en tiempo constante.
- Los datos del tiquete se sanean antes de imprimirse.
- Registro de auditoría de las acciones.

## Tecnologías
Electron · React · Vite · SQLite (better-sqlite3) · Playwright

El código fuente es privado; puedo mostrarlo en una entrevista.
