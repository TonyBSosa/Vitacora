# POC-06 — Alexa, voz y confirmación segura

SDD-02B. Orden **7**, P1 condicionado a viabilidad. **No ejecutada / no autorizada**. RF-06.05/07/10, RF-05.08, RF-03 y RNF-02/04.

## Hipótesis, versiones y dependencias

Un dispositivo/locale Alexa concretos pueden vincular una identidad de prueba y registrar un movimiento por voz mediante la API común con confirmación explícita. Reconocer una voz no autentica por sí solo al propietario financiero ni demuestra que funcione en el teléfono/dispositivo objetivo.

Base [POC_PROTOCOL](POC_PROTOCOL.md), POC-02/VF y contrato externo validado en POC-07/REST. Dispositivo, firmware/app, locale, versión de skill/SDK, región y emisor OAuth PENDING de selección. No se ha demostrado que Better Auth administrado sea el emisor de account linking requerido; resolver antes de implementar conexión.

## Procedimiento reproducible futuro

1. Confirmar disponibilidad/idioma/dispositivo, términos de cuenta de desarrollador y método de account linking; revisar OAuth/costos sin publicar una skill por defecto.
2. Congelar versiones/configuración y preparar usuarios A/B ficticios; comprobar vinculación, scopes, expiración y revocación.
3. Probar diez intenciones de voz sintéticas propuestas, con importe/moneda/categoría claros y ambiguos. Mostrar/leer sugerencias como tales y aclarar solo ambigüedad relevante.
4. Confirmar/cancelar por el canal elegido y vincular el acto a propuesta inmutable/versionada/única. Validar origen de solicitudes, replay, usuario incorrecto y hogar compartido.
5. Probar respuesta perdida tras commit, repetición de voz y desvinculación/revocación; el resultado debe reutilizar VF y no crear un segundo motor financiero.
6. Registrar funcionamiento end-to-end en el dispositivo exacto o limitación verificable; no considerar un simulador aislado como evidencia de dispositivo físico.
7. Decidir continuar/contingencia con un límite de investigación propuesto de una jornada disponible, sujeto a revisión humana, sin desplazar P0 silenciosamente.

## Datos y criterios medibles

Diez frases positivas y diez casos de permisos/replay/ambigüedad como propuesta; finanzas y cuentas sintéticas. La identidad de quien comparte un dispositivo debe tratarse con privacidad, sin revelar saldos en voz por defecto.

| ID | Criterio de salida |
| --- | --- |
| CA-POC-06-01 | Dispositivo/locale/versiones y account linking reales de prueba documentados; identidad valida propia y desvinculación comprobadas. |
| CA-POC-06-02 | Interpretaciones muestran propuesta/sugerencias; ambigüedad relevante se aclara y cancelación no registra. Reportar resultado de cada frase, no exactitud universal. |
| CA-POC-06-03 | Confirmación explícita crea una operación exacta; replay/reintento no crea otra. Propuesta alterada o vencida no se ejecuta. |
| CA-POC-06-04 | Cero accesos/mutaciones con usuario/token ajeno, revocado o inválido; verificar solicitudes externas y permisos de hogar compartido. |
| CA-POC-06-05 | Evidencia de operación completa en el objetivo acordado, costos y límites; si no funciona, informe de inviabilidad sin declarar Alexa integrada. |

## Evidencia, riesgos y costos

Video/capturas sintéticos y versiones, flujo vinculación-confirmación-revocación, tabla de frases/errores y trazas saneadas sin tokens. RISK-04/06/09: identidad, compatibilidad y tiempo invertido.

Costos estimados **PENDING de cotización**: dispositivo/cuenta si aplica, endpoint/hosting, solicitudes, emisor OAuth e inferencia/transcripción. Si se reutiliza infraestructura ya cubierta, costo incremental podría ser pequeño, pero no asumir gratuidad ni inventar total. Resolverlo antes de ejecutar. Objetivo 0/máximo 10 y autorizaciones en [OPERATIONS](../OPERATIONS.md).

## Limpieza y alternativa ante fallo

Desvincular identidades de prueba, revocar tokens, retirar skill/endpoint solo si fueron creados para la PoC y se autoriza su eliminación; no tocar cuentas o recursos previos. Si falla región/dispositivo/confirmación, mantener API común y registro por canales de la app; documentar Alexa no viable y solicitar decisión, sin introducir otro proveedor obligatorio ni debilitar confirmación.
