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
