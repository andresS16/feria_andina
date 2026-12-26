# Comparativa M1 · calcularTotal

## Herramientas usadas
- Herramienta A: GitHub Copilot (`feat/m1-herramienta-a`, plan gratuito)
- Herramienta B: Google Antigravity en VS Code con Gemini Helium High (`feat/m1-antigravity`, Starter Quota)

## Comparación
| Criterio | Copilot | Antigravity  |
|---|---|---|
| Tiempo hasta una versión aceptable | Más lento; hubo que revisar y controlar cambios en `.gitignore` y consola | Rápido; creó los dos archivos en un solo paso |
| Correcciones necesarias | Revisar y controlar el cambio que hizo en `.gitignore` | Ninguna sobre el alcance; quedó pendiente instalar Vitest si se quiere correr `npm test` |
| Tests (¿pasan? ¿cubren casos borde?) | Creó tests con Vitest (no hay `package.json`/Vitest instalado todavía) | Creó `calcularTotal.test.ts` (vacío, descuento, redondeo y cantidad negativa). Validó la lógica con Node (`node:assert/strict`); falta Vitest para correrlos |
| Fidelidad a AGENTS.md | Parcial; modificó `.gitignore` sin que se lo pidiera | Alta; respetó TypeScript estricto sin `any`, nombres en español y no agregó dependencias sin avisar |

## Qué acepté, qué corregí y por qué
- **Acepté:** los archivos `calcularTotal.ts` y `calcularTotal.test.ts` en ambas ramas.
- **Corregí:** el manejo de `.gitignore` en la rama de Copilot (lo dejé solo en esa rama para no mezclarlo con `main`). En Antigravity no le pedí inicializar `package.json` ni Vitest para no ensuciar la comparativa.
- **Por qué:** para comparar las dos herramientas con la misma regla y mantener cada rama enfocada en su tarea.

## Un caso borde que el prompt no contemplaba
Descuento mayor a `1` (por ejemplo `1.5`), que daría un total negativo.

## Para qué tarea usaría cada herramienta
- Todavía no tengo definido qué rol fijo darle a cada agente: con una sola prueba no me alcanza para elegir cuál es mejor. De Copilot no me gustó que tocara `.gitignore` sin pedirlo, y aunque tiene sentido revisar lo que hace, tantas confirmaciones para ejecutar pruebas lo vuelven lento. Antigravity me pareció más limpio, más rápido y respetó el alcance pidiendo confirmación antes de sumar dependencias. Necesito más tareas (y más trabajo real) para definir bien qué tipo de tarea le asigno a cada uno.