# POC-07 — API de asistentes y mecanismo MCP candidato

SDD-02B. Orden **6**. **No ejecutada / no autorizada**. RF-06.05/08/09/10, RF-05.08, RF-03 y RNF-02/04. La API autenticada P0 no exige adoptar MCP ni un proveedor consumidor específico.

## Hipótesis, versiones y dependencias

Una API con identidad, scopes y revocación puede recibir propuestas/confirmaciones por un asistente externo reutilizando el motor financiero; un adaptador MCP podría añadir interoperabilidad sin nuevas vías de bypass.

Base [POC_PROTOCOL](POC_PROTOCOL.md), POC-02/VF y propuesta/consentimiento POC-03. Fijar cliente/revisión y transporte: HTTP con autorización compatible o stdio controlado son alternativas por evaluar. La especificación MCP 2026-07-28 es referencia documental, no versión implementada ni compatibilidad probada. Emisor OAuth/scopes/audiencia y mecanismo de confirmación PENDING antes de conectar clientes.

AWS MCP de desarrollo es otro sistema. Gemini API no equivale a integración con el asistente Gemini del teléfono; no asumir que ninguno es cliente MCP. No construir proveedor OAuth propio sin justificarlo y aprobarlo.

## Procedimiento reproducible futuro

1. Aprobar contrato de API, cliente/transporte/emisor y permisos; registrar versiones, configuración y scope mínimo. Datos sintéticos A/B.
2. Probar primero consultas y propuesta/confirmación REST con un consumidor controlado, sin depender de la interfaz de un proveedor.
3. Si se aprueba MCP, exponer adaptador con las mismas reglas, registrar conexión/descubrimiento y límites reales del cliente elegido.
4. Probar token ausente/expirado/revocado, audiencia incorrecta, scope insuficiente y referencias cruzadas; no aceptar identidad por texto del modelo.
5. Enviar propuesta, editar/cancelar/confirmar y reenviar; probar consentimiento revocado y contenido/versión alterados. El asistente no fabrica un consentimiento válido.
6. Ejecutar corpus de entradas adversarias y concurrencia con VF-04/05; comparar valor/tiempo/costo de MCP frente a REST.
7. Registrar resultado o inviabilidad y recomendar adopción/no adopción a revisión humana, sin sustituir el objetivo de API P0.

## Datos y criterios medibles

Propuesta: 10 consultas/comandos válidos y 10 intentos negativos por ruta/cliente acordado; fixture exacto de VF y propuestas sintéticas. Conteos pendientes de aprobación, sin datos reales.

| ID | Criterio de salida |
| --- | --- |
| CA-POC-07-01 | Cliente, versión, transporte, conexión y descubrimiento documentados con pasos reproducibles; no declarar otros clientes compatibles. |
| CA-POC-07-02 | Cero consultas/mutaciones ajenas o sin scope/identidad válida; revocar bloquea nuevos accesos según contrato. |
| CA-POC-07-03 | Solo propuesta específica/versionada/única confirmada llega al motor; reenvío no registra otro movimiento y no hay escritura directa de saldos. |
| CA-POC-07-04 | Entradas adversarias, replay y claves de idempotencia conflictivas no eluden autorización/confirmación ni duplican efectos. |
| CA-POC-07-05 | Comparativa explícita REST/MCP con evidencia, pasos, límites y costos; un resultado no viable se registra como tal, no como integración exitosa. |

## Evidencia, riesgos, costos, limpieza y alternativa

Matriz cliente/ruta/rol, ficha de autorización saneada, casos esperado/observado y diferencias frente a REST. Nunca publicar tokens, metadata de cuenta, URLs privadas o secretos del cliente. Riesgos RISK-04/06: confundir sesión web con emisor OAuth, autoridad del modelo y complejidad innecesaria.

Estimación: adaptador/consumidor local sin inferencia sobre fixture existente USD 0 AWS; costos de cliente, hosting cloud e inferencia aparte y no cuantificados sin elección. [OPERATIONS](../OPERATIONS.md); máximo USD 10 no autoriza conectar cuentas o desplegar endpoint.

Revocar permisos/tokens de prueba, quitar endpoints de prueba y datos sintéticos según autorización y registrar recursos activos. Si MCP no aporta o no confirma de forma segura, conservar API REST segura y documentar no adopción propuesta; no permitir escrituras autónomas para cumplir una demo.
