# Registro de sesiones — AIQE Learning Hub

## Sesión 001 — Diagnóstico del entorno

- **Fecha:** 2026-12-29
- **Duración:** 20–30 minutos
- **Etapa:** 0 — Preparación
- **Estado:** Completada

### Objetivo

Comprobar las herramientas base disponibles para comenzar el itinerario de aprendizaje AIQE con TypeScript y Node.js.

### Entorno verificado

| Herramienta | Versión / resultado | Estado |
|---|---|---|
| Node.js | `v26.14.0` | Disponible |
| npm | `11.21.3` | Disponible |
| Git | `2.47.1.windows.1` | Disponible |
| Visual Studio Code | `1.151.1` (x64) | Disponible |
| TypeScript (`tsc`) | El comando no se reconoce | Pendiente |

### Espacio de trabajo

- Directorio de trabajo creado: `C:\Users\Daniel\Development`
- VS Code puede ejecutarse desde la terminal mediante `code`.

### Observaciones

- TypeScript no está instalado globalmente o no está disponible en el PATH.
- No se considera un bloqueo. Se instalará localmente como dependencia de desarrollo cuando inicialicemos el proyecto, para mantener versiones reproducibles.
- No se ha inicializado todavía ningún proyecto ni instalado el SDK de MCP.
- `order-mcp-server` permanece planificado para la Etapa 4, de acuerdo con la decisión D-001.

### Resultado

Diagnóstico inicial completado. El entorno base de Node.js, npm, Git y VS Code está disponible.

### Próximo paso

Continuar la Etapa 0 preparando TypeScript de forma local dentro de un proyecto de práctica, y revisar `package.json`, `tsconfig.json` y los scripts de compilación. No adelantar la implementación de MCP.

### Nota de ritmo

Mantener sesiones de 20–30 minutos, avanzando poco a poco. Si un objetivo no se termina en una sesión, registrar el siguiente paso y retomarlo después, sin penalización.

## Sesión 002 — TypeScript: preparación y compilación

- **Fecha:** 2026-12-30
- **Duración:** No registrada
- **Etapa:** 0 — Preparación
- **Estado:** Completada (la Etapa 0 sigue en progreso)
- **Reporte técnico:** Ecleia. **Consolidación:** Tessia.

### Objetivo

Instalar TypeScript de forma local, configurar la compilación y entender cómo se transforma el código TypeScript en JavaScript.

### Actividades completadas

- Instalación local de TypeScript mediante npm.
- Configuración inicial de `tsconfig.json`.
- Comprensión de `rootDir` y `outDir`.
- Creación de `src/index.ts`.
- Compilación mediante `npx tsc`.
- Ejecución del JavaScript generado mediante Node.js.
- Comprensión de la eliminación de anotaciones de tipos (type erasure).
- Experimentación con errores de asignación de tipos.
- Validación del comportamiento de `noEmitOnError`.
- Confirmación de que los archivos generados anteriormente pueden permanecer cuando una compilación falla.

### Evidencias observadas

- TypeScript reportó `TS2322` al asignar un `number` a un `string`.
- Sin `noEmitOnError`, se generó JavaScript pese al error.
- Con `noEmitOnError: true`, se conservó el archivo anterior y no se generó una nueva salida.
- Se restauró el código válido, y la compilación y la ejecución finalizaron correctamente.

### Conceptos aprendidos

- Los tipos de TypeScript solo existen en compilación; el JavaScript generado no los conserva.
- Un error de tipos no impide por sí solo generar JavaScript, salvo que se active `noEmitOnError`.
- Una carpeta de salida puede contener archivos de una compilación anterior, así que conviene no asumir que reflejan el código actual.

### Avance frente a la Etapa 0

Comparación con la propuesta de criterios de salida, todavía pendiente de aprobación de Dan:

| Criterio propuesto | Estado |
|---|---|
| Proyecto pequeño con TypeScript instalado localmente | En progreso |
| Explicar `package.json`, `package-lock.json`, `tsconfig.json` y `node_modules` | Parcial: `tsconfig.json` trabajado |
| Compilar y ejecutar con scripts de npm | Parcial: compilado con `npx tsc` y ejecutado con Node.js; faltan scripts de npm |
| Módulos, tipos básicos y manejo de errores | Parcial: tipos básicos y errores de tipos |
| Prueba positiva y negativa con Vitest | Pendiente |
| Git, `.gitignore` y README breve | Pendiente |

### Pendientes

- Revisar `git status`.
- Verificar que los archivos fuente y de configuración estén contemplados en Git.
- Todavía no se ha hecho ningún commit.

### Próximo paso

Revisar `git status`, preparar `.gitignore` y hacer el primer commit del proyecto de práctica. Después, añadir scripts de npm para compilar y ejecutar.

La Etapa 0 no se marca como completada hasta validar sus criterios de salida.
