# POC-03 — IA, lenguaje natural y propuestas confirmables

SDD-02B. Orden **4**. **No ejecutada / no autorizada**. RF-03, RF-05.01/07/08/09/10, RF-06.02/04/09/10 y RF-11. DEC-06 política aprobada; Bedrock candidato pendiente de modelo/región/presupuesto.

## Hipótesis, versiones y dependencias

Un modelo accesible puede interpretar gastos en español, sugerir datos faltantes de forma visible, adaptar explicaciones y conservar contexto mínimo sin modificar movimientos ni reglas antes de confirmación. Memoria selectiva estructurada, no infraestructura vectorial.

Base [POC_PROTOCOL](POC_PROTOCOL.md), POC-01/02 y contrato común de motor/confirmación. Modelo exacto, revisión, SDK/API, región, límites y precios PENDING; congelarlos antes de ejecutar. No basta elegir el nombre comercial del proveedor. POC-05 decide captura/transcripción para probar voz; aquí la entrada primaria es texto o transcripción sintética.

## Procedimiento reproducible futuro

1. Aprobar modelo/región/acceso/costo y dataset anotado; fijar instrucciones, esquema y versión, contexto permitido y máximo de llamadas/reintentos. Sin datos reales.
2. Preparar 100 casos propuestos en cinco grupos de 20: explícitos, ambigüedad relevante, sugerencias desde preferencias, entradas adversarias y contexto/revocación/memoria. Cada caso tiene anotación humana independiente.
3. Interpretar en propuestas sin escribir; mostrar qué se extrajo, qué se sugirió y qué necesita aclaración. Ejemplo: «Registra 800 lempiras de gasolina».
4. Confirmar/editar/cancelar usando propuesta específica, inmutable, versionada y única; comprobar alteración, reenvío, caducidad y permiso revocado en la frontera del servidor.
5. Editar/eliminar memoria propia y repetir consulta; comprobar ausencia del dato eliminado y de información de B. No guardar toda conversación por defecto.
6. Pedir explicación/proyección y siguiente misión: invocar el motor determinista/reglas aprobadas; rechazar instrucciones que otorguen permisos o XP.
7. Registrar resultados por campo/caso, latencia, consumo y costo; separar interpretación del cálculo. Repetir solo lo planificado, registrando fallos y bloqueos.

## Criterios medibles de aceptación

Umbrales de calidad/latencia y corpus son **PROVISIONAL, pendientes de aprobación antes de ejecutar**. Consentimiento/confirmación/aislamiento sí son garantías aprobadas.

| ID | Criterio de salida |
| --- | --- |
| CA-POC-03-01 | Propuesta: ≥95% de coincidencia en importe/moneda/tipo de los casos explícitos anotados, resultados completos por campo y cero hechos inventados aceptados silenciosamente. Resultado no equivale a exactitud general. |
| CA-POC-03-02 | En los casos ambiguos el flujo pide la aclaración relevante o muestra sugerencia editable; una preferencia no se convierte en hecho sin confirmación. |
| CA-POC-03-03 | Cero modificaciones ante cancelar/no confirmar/propuesta alterada u obsoleta; reenvío tras confirmar no crea otra operación. |
| CA-POC-03-04 | Simulaciones iguales al oráculo/motor para entradas iguales; ninguna salida del modelo escribe saldos o define reglas de progreso. |
| CA-POC-03-05 | Cero datos ajenos en el corpus probado; revocación bloquea accesos nuevos y propuestas pendientes según política aprobada. Edición/eliminación de memoria cambia contexto futuro. |
| CA-POC-03-06 | Propuesta de p95 ≤10 s para interpretación textual en ambiente registrado, con arranque frío separado; costo dentro del lote autorizado. No omitir corrección para lograr el tiempo. |

## Evidencia, riesgos y costos

Dataset anotado/hash, modelo/región/endpoint/versiones, prompts/configuración saneados, tabla esperado/observado, correcciones, prueba de consentimiento/memoria/propuesta y tokens/latencia/costo. Evidencia actual: ninguna ejecución.

RISK-03/04/05/14: semántica incorrecta, contexto excesivo, inyección y delegación de autoridad al modelo. No considerar schema JSON prueba de verdad del contenido.

Estimación ilustrativa de [OPERATIONS](../OPERATIONS.md): 100 solicitudes de 2000 tokens entrada/500 salida serían USD 0.185 con la tarifa de referencia allí indicada; modelo/tarifa regional efectivos no seleccionados, ni reintentos/servicios auxiliares incluidos. Verificar total y obtener autorización explícita antes de inferencias; el máximo USD 10 no autoriza este lote.

## Limpieza y alternativa ante fallo

Eliminar datos/memoria/propuestas de prueba según política, sanear logs y conservar solo evidencia autorizada; no borrar originales privados del repositorio. Si acceso o calidad falla, comparar otro modelo disponible con costo aprobado, reforzar validación/clarificación y mantener captura manual como respaldo visible. No afirmar que el respaldo manual satisface por sí solo la IA P0 ni añadir RAG/vectorización para ocultar el fallo.
