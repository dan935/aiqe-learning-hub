# Decisiones — AIQE Learning Hub

## D-001: Seguir las etapas del roadmap en orden estricto

- **Fecha:** 2026-12-29
- **Decisión:** Recorrer el roadmap en orden estricto, de la Etapa 0 a la Etapa 6.
- **Contexto:** El contexto maestro indicaba tres comienzos distintos: la Etapa 0 del roadmap (sección 6), la rotación de diez temas (sección 7) y el arranque de `order-mcp-server` (sección 9).
- **Alternativas consideradas:**
  - Comprobar la Etapa 0 y luego alternar las etapas 1 y 2.
  - Empezar con la rotación de diez temas.
  - Empezar directamente con `order-mcp-server`.
- **Motivo:** Pendiente de que Dan lo indique.
- **Impacto:**
  - El primer paso es la Etapa 0 (Preparación), empezando por revisar `node -v` y `npm -v`.
  - Los temas de la rotación se trabajan dentro de la etapa a la que pertenecen.
  - La elección de la versión del SDK MCP y el inicio de `order-mcp-server` se mueven a la Etapa 4.
  - La distribución semanal de 2–3 sesiones AIQE y el resto de fundamentos SDET no se cumple de forma natural con etapas en orden estricto. Resuelto en D-002.
- **Aprobación:** Aprobada por Dan el 2026-12-29.

## D-002: El enfoque de cada sesión lo define la etapa activa

- **Fecha:** 2026-12-29
- **Decisión:**
  - Se mantienen las sesiones de 20–30 minutos.
  - Se siguen las etapas en orden estricto.
  - Los temas se adaptan a la etapa activa.
  - Se elimina la cuota semanal fija de 2–3 sesiones AIQE.
  - Los avances y las decisiones se registran en el repositorio.
  - Cada etapa necesita criterios de salida claros para saber cuándo continuar.
- **Contexto:** D-001 estableció el orden estricto de etapas, que no encajaba con la distribución semanal fija. Propuesta de Ecleia, respaldada por Tessia.
- **Alternativas consideradas:** Mantener la cuota semanal o ajustarla.
- **Motivo:** Evitar una cuota artificial y avanzar con dirección, con criterios claros para pasar de etapa.
- **Impacto:**
  - Durante las etapas 0 y 1 no se exigen sesiones AIQE.
  - Los criterios de salida detallados se propondrán aparte y requieren aprobación de Dan.
- **Aprobación:** Aprobada por Dan el 2026-12-29.

## D-003: División de responsabilidades para registrar el progreso

- **Fecha:** 2026-12-30
- **Decisión:**
  - Ecleia registra ejercicios, resultados, errores, conceptos aprendidos y observaciones técnicas en un reporte técnico de cada sesión.
  - Tessia consolida ese reporte en `progress/SESSIONS.md`, evalúa hitos y mantiene el estado de la etapa.
  - Fhrix investiga o experimenta cuando se necesite validar herramientas, estándares o tecnologías.
  - Dan revisa y aprueba los cambios y decisiones.
- **Contexto:** Propuesta de Ecleia tras la Sesión 002, para respetar los roles del equipo.
- **Alternativas consideradas:** Que cada integrante documentara el progreso por su cuenta.
- **Motivo:** Evitar que cada una documente el progreso de forma diferente y mantener una sola fuente de verdad.
- **Impacto:** Cada sesión produce un reporte técnico de Ecleia que Tessia contrasta con el contexto maestro y los criterios de salida antes de actualizar la documentación.
- **Aprobación:** Aprobada por Dan el 2026-12-30.

## D-004: Criterios de salida por etapa

- **Fecha:** 2026-12-30
- **Decisión:** Adoptar los criterios de salida de `EXIT_CRITERIA.md` para las etapas 0 a 6.
- **Contexto:** D-002 estableció que cada etapa necesita criterios de salida claros. Tessia los propuso el 2026-12-29.
- **Alternativas consideradas:** Dividir la Etapa 4 en dos hitos (servidor MCP por un lado, cliente y agente por otro). Se mantuvo como una sola etapa.
- **Motivo:** Saber con evidencia verificable cuándo está lista cada etapa.
- **Impacto:**
  - Una etapa se cierra solo cuando Dan cumple sus criterios y lo confirma.
  - La Etapa 0 sigue en progreso.
- **Aprobación:** Aprobada por Dan el 2026-12-30.

## D-005: Los proyectos del portafolio viven en `Proyectos/` dentro del Learning Hub

- **Fecha:** 2026-12-30
- **Decisión:** Los proyectos del portafolio se desarrollan dentro de la carpeta `Proyectos/` del repositorio `aiqe-learning-hub`, cada uno en su propia carpeta e independiente de los demás.
- **Contexto:** Dan lo había acordado antes con Ecleia, pero ese acuerdo no llegó a registrarse. El contexto maestro todavía indicaba un repositorio GitHub independiente por proyecto y que no se usaría un monorepo. Ecleia detectó la contradicción en su auditoría del 2026-12-30; ese acuerdo previo no tenía número asignado en `DECISIONS.md`, así que se registra como D-005 y se conserva la numeración existente.
- **Alternativas consideradas:** Un repositorio GitHub independiente por proyecto, como indicaba el contexto maestro.
- **Motivo:** Decisión de Dan.
- **Impacto:**
  - Se reemplaza la indicación anterior de un repositorio independiente por proyecto.
  - `order-mcp-server` se desarrollará en `Proyectos/order-mcp-server/` durante la Etapa 4.
  - Cada proyecto mantiene su propio `package.json`, README, pruebas y documentación.
  - Se actualizaron `AIQE_CONTEXT_MASTER.md` y `EXIT_CRITERIA.md`.
- **Aprobación:** Confirmada por Dan el 2026-12-30.
