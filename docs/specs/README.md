# Especificaciones y planes de PoC — SDD-02B

Planes actualizados; **ninguna PoC ejecutada ni autorizada por esta etapa**. Protocolo de versiones/preflight, evidencia, costos y limpieza: [POC_PROTOCOL](POC_PROTOCOL.md). Producto y políticas aprobadas no equivalen a stack validado.

## Orden de preparación y ejecución futura aprobable

| Orden | ID / plan | Objetivo y puerta |
| --- | --- | --- |
| 1 | [POC-01](POC-01-amplify.md) | Runtime/versiones/Amplify/PostgreSQL y VF-01; local separado de cloud. Docker/Finch no están en PATH observado. |
| 2 | [POC-02](POC-02-auth-isolation.md) | Identidad, RLS/bypass, comandos atómicos y VF-02 a VF-06; DEC-01/02 se deciden con evidencia. |
| 3 | [POC-05](POC-05-pwa.md) | PWA, sesión, cámara/micrófono y privacidad online; no registro offline. |
| 4 | [POC-03](POC-03-spanish-expenses.md) | Español, contexto/memoria y propuestas confirmables. |
| 5 | [POC-04](POC-04-honduran-receipts.md) | Facturas, almacenamiento temporal y borrado físico/seguro. |
| 6 | [POC-07](POC-07-mcp-assistants.md) | API externa y MCP candidato, compartiendo motor y permisos. |
| 7 | [POC-06](POC-06-alexa.md) | Alexa en dispositivo/locale real, condicionada a viabilidad. |

El gate **VF-01 a VF-06** está en [TESTING](../TESTING.md), integrado en POC-01/02; no es octava PoC. Investigación Gemini distingue API de asistente del teléfono; ninguno está integrado o es dependencia obligatoria de entrega.

## Especificación funcional nueva

[SPEC-RF11 — acompañamiento progresivo P0](SPEC-RF11-progressive-guidance.md): etapas/misiones declarativas, reanudación, continuar/terminar, dashboard y herramientas sin espera por rango; criterios CA-GUIDE. Catálogo y valores aún por aprobar, sin código.

## Qué significa preparado

Cada plan tiene hipótesis, dependencias/versiones candidatas, pasos reproducibles parametrizados, datos sintéticos, criterios medibles, evidencia, riesgos, estimación/cotización, limpieza y contingencia. La ficha exacta, los parámetros que afecten aceptación, el presupuesto por prueba y la autorización deben cerrarse antes de ejecutar. No convertir un campo PENDING en una comprobación satisfecha.

Para POC-01 puede autorizarse primero preflight/local sin esperar modelos IA o fórmulas bancarias completas. La ausencia de runtime y autorización sí impide ejecutar hoy esa ruta. La fase cloud requiere verificación/autorización distinta, aunque el objetivo sea USD 0.

Usar las [plantillas](../templates/FEATURE_SPEC.md) para nuevas especificaciones; no instalar dependencias o iniciar PoC al cerrar SDD-02B.
