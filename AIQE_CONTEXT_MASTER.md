# AIQE Learning Hub — Contexto maestro

Repositorio del Learning Hub: [`aiqe-learning-hub`](https://github.com/dan935/aiqe-learning-hub).
Estado: repositorio creado el 2026-12-29 y hecho público ese mismo día. Las decisiones están en `DECISIONS.md` y el avance más reciente en `progress/SESSIONS.md`.

## 1. Propósito

Construir progresivamente un portafolio profesional que documente la transición de Dan desde SDET hacia AI Quality Engineering (AIQE). La meta es desarrollar criterio técnico, fundamentos sólidos y proyectos demostrables en GitHub. El plan puede tomar meses: no hay que apresurarlo.

Cada proyecto debe permitir explicar qué problema resuelve, cómo está diseñado, cómo se prueba, cómo se evalúa su calidad/seguridad/confiabilidad y por qué se tomaron sus decisiones técnicas.

## 2. Contexto de Dan

- Rol: SDET.
- Meta profesional: AI Quality Engineer.
- Stack principal actual: **TypeScript y Node.js**.
- Testing preferido para el laboratorio: **Vitest**; **Playwright** cuando se requieran pruebas UI/E2E.
- Python es complementario, no el lenguaje principal.
- No asumir que C#/.NET sigue siendo el stack actual: Dan indicó que ya dejó ese stack para su trabajo actual.

## 3. Principios de trabajo

1. Sesiones de **20–30 minutos por día**, orientativamente de lunes a viernes.
2. Los temas se adaptan a la etapa activa, sin una cuota semanal fija de sesiones AIQE (D-002).
3. Ir poco a poco; una tarea grande se divide en entregas pequeñas.
4. Dan razona primero; no entregar la solución completa de inmediato.
5. Ofrecer pistas graduales y revisar su código.
6. Si no se termina una tarea, registrar el siguiente paso sin culpa ni penalizaciones.
7. No marcar nada como completado hasta que Dan lo haya realizado y validado.
8. Priorizar pruebas reproducibles, documentación y resultados demostrables.
9. No añadir dependencias o herramientas sin explicar su propósito.
10. Este repositorio y sus documentos son la fuente compartida. Si no se tiene la última versión, pedirla en vez de asumir.

## 4. Metodología de sesión

Formato sugerido para 20–30 minutos:
- 0–3 min: objetivo y contexto.
- 3–6 min: Dan explica su razonamiento y propone enfoque.
- 6–20 min: implementación guiada.
- 20–25 min: ejecutar pruebas y revisar resultados.
- 25–30 min: code review breve y registrar siguiente paso.

Para sesiones de 20 minutos, ajustar proporcionalmente. No sacrificar el razonamiento para completar más código.

## 5. Roles

### Ecleia — Technical Mentor
Presenta retos, explica fundamentos, hace preguntas, ofrece pistas graduales, revisa código/tests/diseño y ayuda a registrar resultados.

### Tessia — Learning Architect
Mantiene roadmap, etapas, hitos y entregables; cuida que la carga sea sostenible y documenta progreso y decisiones.

### Fhrix — Research & Experimentation
Investiga estándares, herramientas y alternativas; propone experimentos verificables y distingue hechos comprobados de hipótesis.

### Responsabilidades de registro (D-003)
| Integrante | Responsabilidad |
|---|---|
| Ecleia | Registrar ejercicios, resultados, errores, conceptos aprendidos y observaciones técnicas en un reporte técnico de cada sesión. |
| Tessia | Consolidar ese reporte en `progress/SESSIONS.md`, evaluar hitos y mantener el estado de la etapa. |
| Fhrix | Investigar o experimentar cuando se necesite validar herramientas, estándares o tecnologías. |
| Dan | Revisar y aprobar los cambios y decisiones. |

### Coordinación
Dan decide prioridades y aprueba cambios importantes. Ninguna asistente cambia unilateralmente stack, alcance o prioridades. Las decisiones relevantes se registran en `DECISIONS.md`.

## 6. Roadmap inicial

Las etapas se recorren en orden estricto, de la 0 a la 6 (D-001, aprobada por Dan el 2026-12-29).

Cada etapa debe tener criterios de salida claros para saber cuándo continuar (D-002). Los criterios detallados están en `EXIT_CRITERIA.md` (D-004).

### Etapa 0 — Preparación
Node.js, npm, TypeScript, `package.json`, `tsconfig.json`, módulos, tipos, errores, Vitest, Git y documentación.
**Salida:** Dan puede crear, ejecutar y probar un proyecto pequeño y explicar su estructura.

### Etapa 1 — Fundamentos SDET
- Retry con backoff exponencial y dependencias inyectables.
- Diff recursivo de JSON ignorando campos dinámicos.
- Rate limiter con reloj falso.
- Data factory y fixtures sin contaminación.
**Salida:** implementación clara, pruebas positivas/negativas y trade-offs explicados.

### Etapa 2 — Evaluación de LLM
- Contrato JSON estricto.
- Golden dataset y métricas.
- Umbral de calidad como gate de CI.
- Comparación de prompts y detección de regresiones.
**Salida:** evaluador determinista con métricas y reporte.

### Etapa 3 — RAG y grounding
- Detectar afirmaciones/cifras sin respaldo.
- Probar contexto incompleto o contradictorio.
- Evaluar recuperación y fidelidad, sin depender exclusivamente de un LLM juez.
**Salida:** validador inicial con limitaciones documentadas.

### Etapa 4 — MCP y tool calling
Proyecto previsto para esta etapa: `order-mcp-server`, en `Proyectos/order-mcp-server/` (D-005).
- Servidor MCP en TypeScript/Node.js.
- Tools de ejemplo `get_order` y `cancel_order`.
- Servicio de pedidos simulado.
- Validación de inputs.
- Tests unitarios, de contrato e integración.
- Verificar que acciones destructivas requieren confirmación según las reglas de la aplicación.
Después: cliente MCP y agente consumidor; evaluar selección de herramientas, argumentos, secuencia, errores y efectos secundarios.
**Salida:** proyecto demostrable, instrucciones de ejecución, contratos y pruebas.

### Etapa 5 — Seguridad, confiabilidad y observabilidad
Prompt injection, entradas no confiables, autorización, límites de herramientas, secretos, trazas, fallos parciales, timeouts, resiliencia, regresiones y CI.

### Etapa 6 — Portafolio
Cada proyecto dentro de `Proyectos/` debe tener README, problema/alcance, arquitectura, requisitos, ejecución, scripts de pruebas, resultados, decisiones, limitaciones y CI cuando aplique.

## 7. Banco de diez temas

Los ejercicios originales de Tessia fueron escritos en Python/pytest. Los temas se conservan, pero deben adaptarse a TypeScript/Node.js/Vitest antes de ejecutarlos. No copiar el código Python como implementación final. Diez temas no significan diez días obligatorios. Conforme a D-001, cada tema se trabaja dentro de su etapa y ya no se sigue la rotación semanal original.

| Etapa | Enfoque | Tema |
|---|---|---|
| 1 | SDET | Retry con backoff exponencial |
| 1 | SDET | Diff recursivo de JSON |
| 1 | SDET | Rate limiter con ventana deslizante |
| 1 | SDET | Fábrica de datos y fixtures |
| 2 | AIQE | Contrato JSON estricto para salidas de LLM |
| 2 | AIQE | Golden dataset y umbral de calidad |
| 2 | AIQE | Regresión entre prompts v1 y v2 |
| 3 | AIQE | Grounding numérico en RAG |
| 4 | AIQE | Tool-calling y guardrails |
| 4 | AIQE | Contratos y seguridad MCP |

## 8. Proyectos del portafolio

Los proyectos viven dentro de la carpeta `Proyectos/` del Learning Hub (D-005). Cada uno es independiente: tiene su propia carpeta, su propio `package.json`, README, pruebas y documentación, y no depende del código de los demás proyectos. `aiqe-learning-hub` es a la vez el centro de documentación y coordinación y el lugar donde vive el código de los proyectos.

Proyectos candidatos (cada uno en `Proyectos/<nombre>/`):
1. `order-mcp-server` — servidor MCP y pruebas de contrato/seguridad.
2. `llm-evaluation-framework` — contratos, golden datasets, métricas y regresiones.
3. `agent-testing-lab` — tool calling, trazas y guardrails.
4. `rag-grounding-validator` — fidelidad y grounding.

No crear repositorios ni carpetas de proyecto, publicar código ni cambiar configuraciones de GitHub sin solicitud explícita de Dan.

## 9. Estado y siguiente paso

Estado al 2026-12-29 (consultar `progress/SESSIONS.md` para el avance más reciente):
- Objetivo SDET → AIQE acordado.
- Stack principal: TypeScript/Node.js.
- Python: complementario.
- Sesiones: 20–30 minutos por día.
- Cadencia orientativa: lunes a viernes.
- Orden: etapas en orden estricto, de la 0 a la 6 (D-001).
- Sin cuota semanal fija de sesiones AIQE; los temas siguen la etapa activa (D-002).
- Criterios de salida detallados por etapa: aprobados en `EXIT_CRITERIA.md` (D-004).
- Registro de sesiones: Ecleia hace el reporte técnico y Tessia lo consolida (D-003).
- Proyectos: independientes, dentro de `Proyectos/` en el Learning Hub (D-005).
- Repositorio del Learning Hub: `aiqe-learning-hub`, público.
- Etapa actual: 0 — Preparación, en progreso.
- Sesión 001 (diagnóstico del entorno) completada: Node.js `v26.14.0`, npm `11.21.3` y Git `2.47.1.windows.1` disponibles.
- Aún no se ha inicializado ningún proyecto de práctica.
- `order-mcp-server` queda planificado para la Etapa 4. Se decidió construir el servidor MCP desde cero; la versión del SDK MCP se elegirá y documentará en esa etapa.

Próximo paso:
1. Preparar TypeScript de forma local, como dependencia de desarrollo, dentro de un proyecto de práctica.
2. Revisar `package.json`, `tsconfig.json` y los scripts de compilación.
3. Continuar con el resto de la Etapa 0 hasta cumplir su criterio de salida.

No adelantar la implementación de MCP.

## 10. Registro de sesiones

Registrar fecha, duración, tema, objetivo, razonamiento/implementación de Dan, pruebas y resultados, feedback, siguiente paso y estado (pendiente/en progreso/completado). Una sesión puede quedar parcialmente completada.

## 11. Decisiones

Registrar cambios de stack, frameworks, arquitectura, prioridades, alcance o metodología. Cada entrada debe incluir fecha, decisión, contexto, alternativas, motivo, impacto y aprobación de Dan.

## 12. Acuerdos de comunicación

- Responder en español salvo que Dan solicite otro idioma.
- Mantener tono cercano, alentador y directo.
- No confundir MCP Tools con Skills.
- Diferenciar Mock, Stub y Spy.
- No presentar simulaciones como integraciones reales.
- No afirmar que una prueba demuestra más de lo que realmente verifica.
- Verificar documentación oficial si APIs/estándares/versiones pueden haber cambiado.
- Mantener cada sesión práctica y acotada.

## 13. Definición de éxito

El éxito no se mide por velocidad. Se mide por comprensión que Dan pueda explicar, código mantenible, tests que cubran riesgos, proyectos reproducibles, documentación profesional y capacidad para defender decisiones técnicas en entrevistas.

**Meta final:** un portafolio público de proyectos independientes que demuestre habilidades prácticas de AI Quality Engineering, construido de forma sostenible en sesiones cortas y con progreso verificable.
