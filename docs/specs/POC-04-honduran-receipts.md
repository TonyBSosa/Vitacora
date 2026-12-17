# POC-04 — Facturas y eliminación segura de imágenes

SDD-02B. Orden **5**. **No ejecutada / no autorizada**. RF-03, RF-05.02/08, RF-06.03/04/09/10, RNF-02/04. DEC-13 confirma eliminación del original al confirmar/cancelar/vencer; plazos finales y mecanismo todavía PENDING.

## Hipótesis, versiones y dependencias

Un modelo/flujo de extracción puede leer campos esenciales de facturas hondureñas sintéticas y eliminar toda imagen original temporal conforme al plazo aprobado, sin exposición entre usuarios o escritura no confirmada.

Base [POC_PROTOCOL](POC_PROTOCOL.md), POC-02/03 y captura de POC-05. Congelar modelo/revisión/SDK, formato de imagen y región; bucket/mecanismo de limpieza son candidatos, no recursos creados. T-IMG/T-DELETE propuestos en [SECURITY](../SECURITY.md) requieren aprobación; elegir un barrido/reintento confiable y cotizarlo, sin suponer Lifecycle inmediato.

## Procedimiento reproducible futuro

1. Aprobar plazos, formatos/límites, modelo y presupuesto completo, incluyendo S3, limpieza y transferencia. Propuesta de ensayo: JPEG/PNG, hasta 5 MiB, 20 facturas ficticias; límites pendientes de verificar con modelo/hosting.
2. Anotar independientemente monto/moneda, fecha, comercio y productos legibles, con totales/impuestos/descuentos, baja legibilidad y campos ausentes. No usar datos fiscales o tarjetas reales.
3. Cargar temporal privado como A; guardar estado de procesamiento/propiedad sin logs de imagen, URL firmada o datos sensibles.
4. Extraer y presentar campos observados frente a sugeridos; corregir/confirmar o cancelar por propuesta versionada. No crear un gasto por factura y otro por cada producto.
5. Probar confirmación, cancelación, abandono hasta vencimiento, fallo de extracción y fallo/reintento de borrado; medir desde cada evento acceso lógico y eliminación física.
6. Comprobar inexistencia por vía autorizada, copias/versiones temporales y exclusión de backups permanentes; intentar recreación/carga tardía con una URL anterior.
7. Intentar lectura/cambio por B, reuso de objeto/URL, archivo inválido y prompt injection; reenvío de la misma factura y dos compras legítimas parecidas deben distinguirse.
8. Consolidar calidad por campo, borrado, costo y fallos; no dar por aprobado procesamiento si se borró solamente el enlace o el registro de base.

## Criterios medibles de aceptación

Calidad/corpus/tiempos son propuestas pendientes; la prohibición de original permanente y acceso cruzado está aprobada.

| ID | Criterio de salida |
| --- | --- |
| CA-POC-04-01 | Propuesta: ≥95% de coincidencia de importe/moneda en facturas legibles anotadas; reportar fecha/comercio/ítems por separado. Campos ilegibles no se inventan ni se aceptan como hechos sin revisión. |
| CA-POC-04-02 | Ningún movimiento sin confirmación; reintento no duplica, productos no duplican el total y cancelar no persiste cambios contables. |
| CA-POC-04-03 | Cero accesos ajenos por objeto/registro/URL manipulada en los casos probados; carga privada y límites/formato aplicados. |
| CA-POC-04-04 | Documentos adversarios no modifican permisos, reglas o saldos ni exfiltran datos. |
| CA-POC-04-05 | Interpretación no se presenta como autenticación bancaria; no hay copia original permanente en almacenamiento/logs/backups del diseño probado. |
| CA-POC-04-06 | Confirmar/cancelar/vencer dispara borrado; 100% de originales/versiones temporales del corpus se eliminan dentro del T-DELETE aprobado. Verificar carga tardía y reintento sin repetir la operación financiera. |
| CA-POC-04-07 | Propuesta de p95 ≤20 s en extracción, con frío separado y correcciones no excluidas de la medición UX; costo total del lote aprobado registrado. |

Ejecutar reloj de prueba para casos lógicos no prueba por sí solo borrado físico real; registrar timestamps observados y ventana efectiva. El peor caso de la propuesta de SECURITY es 16 minutos desde carga abandonada, no prometer 15.

## Evidencia, riesgos y costos

Conservar hash/anotación del corpus sintético autorizado, tabla de campos y de eventos/borrado/inexistencia, pruebas de objetos ajenos/carga tardía y costo real, sin conservar imágenes originales del flujo de producto. Dataset de prueba y evidencia deben respetar la política aprobada, sin convertir fixtures almacenados en originales privados de usuarios.

RISK-04/05/13: datos de factura, manipulación, versión no borrada, URL que recrea objeto o limpieza solo del cliente. Todos bloquean la aceptación de almacenamiento seguro.

Estimación ilustrativa: 20 páginas bajo los supuestos de [OPERATIONS](../OPERATIONS.md) producen USD 0.05438 de inferencia; **no es costo total**. S3/requests/transferencia/barrido/reintentos pendientes de tarifa/región y diseño. No ejecutar cloud hasta cotizar y autorizar el total; sin fuente de gratuidad verificada no asumir cero.

## Limpieza y contingencia

Verificar retirada de cada original temporal y versiones; eliminar solo recursos/cuentas sintéticos de prueba autorizados, sin tocar datos o diagnósticos originales del repositorio. Si no se cumplen borrado/retención, no habilitar almacenamiento de facturas como solución parcial: revisar mecanismo o extracción temporal alternativa sin persistencia, con nueva validación de privacidad/costo. Si solo fallan ítems ilegibles, mantener corrección de campos esenciales sin fingir productos.
