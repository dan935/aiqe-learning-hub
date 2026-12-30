# Criterios de salida por etapa

**Estado:** aprobados por Dan el 2026-12-30 (D-004). Propuestos por Tessia el 2026-12-29.

Tessia evalúa los hitos con estos criterios; cualquier cambio requiere aprobación de Dan.

## Reglas comunes

- Una etapa se cierra cuando Dan cumple sus criterios y lo confirma. No hay plazo fijo.
- La evidencia (código, pruebas y explicación) queda enlazada en `progress/`.
- En cada etapa, Dan puede explicar con sus palabras qué construyó, por qué y qué limitaciones tiene.
- Si algo no se cumple, se registra como siguiente paso, sin penalización.

## Etapa 0 — Preparación

- [ ] Crear desde cero un proyecto pequeño con Node.js y TypeScript instalado localmente.
- [ ] Explicar para qué sirven `package.json`, `package-lock.json`, `tsconfig.json` y `node_modules`.
- [ ] Compilar y ejecutar el proyecto con scripts de npm.
- [ ] Usar módulos, tipos básicos y manejo de errores en ese proyecto.
- [ ] Escribir y ejecutar al menos una prueba positiva y una negativa con Vitest.
- [ ] Versionar el proyecto con Git y un `.gitignore`, y escribir un README breve.

## Etapa 1 — Fundamentos SDET

- [ ] Implementar en TypeScript los cuatro ejercicios: retry con backoff, diff recursivo de JSON, rate limiter y fábrica de datos.
- [ ] Cubrir cada ejercicio con pruebas positivas, negativas y de casos límite.
- [ ] Probar retry y rate limiter sin esperas reales, usando dependencias inyectables.
- [ ] Demostrar con una prueba que la fábrica y las fixtures no comparten estado.
- [ ] Explicar al menos un trade-off de cada ejercicio.

## Etapa 2 — Evaluación de LLM

- [ ] Validar salidas con un contrato JSON estricto y mensajes de error claros.
- [ ] Construir un golden dataset documentado y calcular métricas, globales y por categoría.
- [ ] Configurar un umbral de calidad como gate de CI y mostrar un caso que aprueba y otro que bloquea.
- [ ] Comparar dos corridas y reportar mejoras, regresiones y regresiones críticas.
- [ ] Generar un reporte reproducible y explicar qué no demuestra un evaluador con datos simulados.

## Etapa 3 — RAG y grounding

- [ ] Detectar cifras o afirmaciones sin respaldo en el contexto.
- [ ] Probar casos con contexto incompleto y contradictorio.
- [ ] Evaluar por separado la recuperación y la fidelidad, con al menos una comprobación que no dependa de un LLM juez.
- [ ] Documentar las limitaciones del validador, con ejemplos de falsos positivos y falsos negativos.

## Etapa 4 — MCP y tool calling

- [ ] Tener `order-mcp-server` en `Proyectos/order-mcp-server/`, con `get_order`, `cancel_order` y un servicio de pedidos simulado.
- [ ] Documentar la versión del SDK MCP elegida.
- [ ] Validar inputs y exigir confirmación para acciones destructivas según las reglas de la aplicación.
- [ ] Incluir pruebas unitarias, de contrato y de integración.
- [ ] Construir un cliente MCP y un agente consumidor, y evaluar selección de herramientas, argumentos, secuencia, errores y efectos secundarios.
- [ ] Dejar instrucciones de ejecución y contratos documentados, indicando qué partes son simuladas.

## Etapa 5 — Seguridad, confiabilidad y observabilidad

- [ ] Aplicar esta etapa sobre un proyecto anterior y documentar sus riesgos principales.
- [ ] Probar prompt injection, entradas no confiables, autorización y límites de herramientas.
- [ ] Verificar que no haya secretos en el repositorio ni en los mensajes de error.
- [ ] Probar fallos parciales, timeouts y el comportamiento de recuperación esperado.
- [ ] Registrar trazas que permitan diagnosticar un fallo.
- [ ] Ejecutar las pruebas de regresión en CI.

## Etapa 6 — Portafolio

- [ ] Cada proyecto de `Proyectos/` incluye un README con problema y alcance, arquitectura, requisitos, ejecución, scripts de pruebas, resultados, decisiones, limitaciones y CI cuando aplique.
- [ ] Verificar que cada proyecto se ejecuta desde un clon limpio del Learning Hub siguiendo solo su README.
- [ ] Revisar que no se publiquen secretos ni datos personales.
- [ ] Defender en una entrevista simulada las decisiones técnicas de cada proyecto.
- [ ] Dan aprueba qué proyectos se presentan en el portafolio.
