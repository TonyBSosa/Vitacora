# Seguridad, privacidad y ciclo de datos

Actualización SDD-02B. Políticas de producto **CONFIRMED**; controles aún no implementados. Mecanismos, plazos concretos y resultados requieren aprobación/PoC según [decisions](decisions/README.md). No se certifica cumplimiento jurídico ni seguridad experimental.

## Identidad y autorización

- Autorización en servidor y aislamiento estricto; validar entradas, consultas parametrizadas, propiedad de todas las relaciones y auditoría de operaciones sensibles.
- RLS/grants explícitos en tablas privadas expuestas. Conexión SQL administrativa o Data API privilegiada puede omitir RLS: verificar autorización allí también; no confiar en UI, matcher o propietario enviado por cliente.
- Mantener un camino común para comandos financieros, incluidas IA/API externa/recurrencias. No dar permisos de tablas que permitan saltarse sus controles.
- No solicitar ni almacenar credenciales bancarias, números completos de tarjetas, CVV o PIN. Tratar posibles datos sensibles incidentales antes de procesar documentos; las pruebas solo contienen sustitutos sintéticos.
- No publicar secretos, tokens, identificadores AWS, información financiera privada ni URLs firmadas en logs, código, capturas o reportes públicos.

## IA, memoria y propuestas

Aprobado en DEC-06: consentimiento revocable, perfil propio autorizado, contexto mínimo por solicitud, memoria selectiva/estructurada editable y eliminable, explicaciones adaptadas y confirmación explícita antes de modificar movimientos.

Contrato conceptual aprobado de confirmación: **propuesta específica, inmutable, versionada y de uso único**. Diseño técnico propuesto: vincular propietario, contenido, versión, fuente, consentimiento, estado y vencimiento; al confirmar, volver a verificar identidad/permiso/versión y consumirla con los efectos financieros de manera atómica. Editar una sugerencia produce nueva versión confirmable, no modifica por detrás lo ya confirmado. Un reenvío no registra otra operación.

Sugerir datos faltantes desde preferencias/historial está permitido si se identifican como sugerencias editables; preguntar solo por ambigüedad relevante no elimina la confirmación final. No tratar sugerencias como hechos observados.

Pendiente: duración de propuesta, revocación ante solicitudes en curso, datos que pueden persistir como memoria, retención del proveedor, borrado de copias y contenido de auditoría. Propuesta conservadora pendiente: verificar consentimiento antes de acceder y antes de escribir; al revocar, invalidar nuevas consultas y confirmaciones pendientes que dependían de ese permiso. Decidir el tratamiento de respuestas ya calculadas sin prometer un borrado remoto no comprobado.

Memoria no equivale a copiar todo el perfil o conversación. Evitar infraestructura vectorial innecesaria. Documentos, voz e instrucciones de terceros son datos no confiables: no pueden otorgar permisos, elegir reglas de XP o modificar políticas/cálculos.

## Facturas: política aprobada

- Extraer datos y eliminar la imagen original; almacenamiento **temporal privado** durante procesamiento.
- Borrar al confirmar, cancelar o vencer el plazo temporal.
- No conservar imágenes originales permanentemente; exportaciones/respaldos y logs no deben introducir copias ocultas de ellas.
- Verificar aislamiento de objetos, acceso por propietario, límites/formato y eliminación, además de la extracción.
- La interpretación de comprobantes nunca certifica autenticidad bancaria.

### Plazo y mecanismo propuestos, pendientes de aprobación

| Parámetro | Propuesta para POC-04 | Estado |
| --- | --- | --- |
| T-IMG | Vencimiento lógico de la carga a los 15 minutos. | PENDING humano; no está configurado. |
| T-DELETE | Objetivo de eliminación física ≤60 segundos tras confirmación, cancelación o vencimiento, incluyendo todas las versiones temporales del objeto. | PENDING humano; peor caso propuesto desde carga abandonada: 16 minutos, no 15. |
| Acceso | Denegar acceso al producirse cualquiera de esos eventos, aunque haya reintento de borrado en curso. | Control propuesto por verificar; comprobar límites de URLs ya emitidas. |
| Evidencia | Registro mínimo de resultado de borrado sin imagen, datos extraídos privados o URL firmada; verificación de inexistencia mediante vía autorizada. | Contrato de auditoría/retención aún pendiente. |

Estos valores son objetivos de prueba propuestos, no promesas cumplidas. Acordar límites finales antes de ejecutar POC-04. La confirmación financiera no debe perderse ni repetirse por un fallo de borrado; el estado de limpieza se reintenta sin repetir el comando financiero.

Hace falta un mecanismo confiable del servidor para abandono/vencimiento; borrar solo desde el cliente o al abrir la app no satisface el requisito. Una regla S3 Lifecycle es defensa adicional, no prueba de borrado dentro de un plazo de minutos: puede haber retraso. Diseñar barrido/reintento y su costo antes de elegir infraestructura; no se ha creado Scheduler, función o bucket. [S3: ciclo de vida](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html).

Las URLs prefirmadas no son confirmaciones de un solo uso. Evaluar duración, reutilización y cargas tardías después de cancelar/borrar; impedir que una URL aún válida reintroduzca un original sin procesamiento/limpieza. Mecanismo —proxy, control de carga o barrido— pendiente de POC-04. No afirmar revocación instantánea de una URL ya emitida sin demostrarla.

Esta política de imágenes del **producto** no autoriza eliminar los originales privados de informes de preparación del **repositorio**, que deben preservarse.

## PWA y sesiones: política aprobada

Conexión obligatoria para toda operación financiera; registro offline **DEFERRED**. Mostrar pantalla informativa sin conexión. No almacenar finanzas privadas en la caché del service worker. Propuesta: cachear únicamente recursos públicos estáticos y la pantalla offline; no respuestas de API, SSR privado, voz o facturas.

Probar instalación, cámara/micrófono, expiración y cambio de sesión. Cerrar sesión o cambiar de usuario no debe mostrar información del anterior por caché, navegación atrás o estado local. No encolar escrituras financieras offline ni enviarlas automáticamente al reconectar. No convertir un estado de error de red en «registro exitoso».

Notificaciones configurables y respetuosas de horarios de descanso; su contenido no debe revelar datos sensibles por defecto. Canal, zona horaria, permisos, prioridades y valores por defecto pendientes, sin asumir proveedor push o jobs gratuitos.

## Privacidad social y permisos externos

Privado por defecto. Compartir datos financieros requiere autorización específica; membresía o amistad no autorizan acceso completo. Permitir revocar; métricas de hábitos no deben revelar montos de origen. No custodiar ni transferir dinero.

API de asistentes: autenticación, scopes, expiración, revocación y confirmación común. Login web no prueba ser un emisor OAuth para Alexa/MCP. Denegar identidad ausente/ajena y validar solicitudes externas. RF-11 no decide permisos: rango y nivel de acompañamiento tampoco.

## Exportación, eliminación, auditoría y respaldos

Exportación y eliminación de datos personales aprobadas. Formato, alcance, retención, auditoría mínima y tratamiento de respaldos pendientes de DEC-13/14. La exportación no debe incluir secretos ni imágenes originales que debían eliminarse. No se fijan obligaciones legales o plazos generales sin confirmación.

Respaldos/restauración comprobables, cifrado y acceso mínimo; excluir objetos temporales originales de una conservación permanente. Conservar historia financiera y personalizaciones no implica conservar datos después de una solicitud válida de eliminación: resolver semántica de auditoría y borrado antes de implementarlos.

## Repositorio y evidencia

Solo datos sintéticos en pruebas y demos públicas. Diagnósticos privados y originales están excluidos en [.gitignore](../.gitignore); el [informe AWS MCP público](../INFORME-AWS-MCP.md) está saneado. No eludir controles Windows. Repetir revisión sensible sobre candidatos reales antes de publicar; la exclusión Git no cifra archivos ni modifica su posible exposición remota pasada, que no se ha consultado.

Validación futura: [POC-02](specs/POC-02-auth-isolation.md), [POC-04](specs/POC-04-honduran-receipts.md), [POC-05](specs/POC-05-pwa.md) y [TESTING](TESTING.md).
