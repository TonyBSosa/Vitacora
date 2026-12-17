# SPEC-RF11 — Acompañamiento financiero progresivo

Estado del requisito: **CONFIRMED P0**, fuente humana SDD-02B. Diseño técnico **PROVISIONAL**, catálogo de misiones y parámetros **PENDING** de aprobación. Ejecución: **no iniciada**. Requisitos RF-11.01 a RF-11.12, RF-01.05/06, RF-05.09/10 y RF-07.12. No contiene código de producto.

## Propósito y límites

Ayudar a empezar y volver a gestionar las finanzas con un siguiente paso relevante, evitando presentar todo el producto simultáneamente. La presentación progresiva no puede convertirse en un permiso, una espera de semanas o una obligación de generar movimientos para avanzar. Una revisión significativa sin ingresos/gastos nuevos puede contar según reglas de DEC-09, todavía por equilibrar.

## Flujo conceptual

1. Preguntar progresivamente por objetivos, conocimientos y situación; permitir omitir y guardar.
2. Proponer configuración inicial según respuestas; cualquier alta financiera usa el contrato habitual y evita duplicados al reanudar.
3. Seleccionar una misión pequeña desde un catálogo reutilizable usando condiciones declarativas y prioridades explícitas. Su catálogo y desempates no están aprobados todavía.
4. Mostrar contexto, acción y herramientas pertinentes; mantener acceso directo a herramientas necesarias aunque no sean el siguiente paso sugerido.
5. Tras completar una etapa, ofrecer «Continuar» o «Terminar por hoy». Ambas conservan progreso; terminar no implica castigo por no gastar/registrar más.
6. Al cambiar la situación, reevaluar pertinencia del siguiente paso sin borrar historia ni modificar saldos/progresión de manera implícita.

Ejemplos de misiones **PROVISIONAL**: revisar una obligación próxima, verificar un saldo o revisar una meta. No se aprueban XP, tiempos de desbloqueo, puntuación o fórmulas por escribir esos ejemplos.

## Diseño técnico propuesto

Un selector declarativo pequeño dentro de la aplicación, sin microservicio ni motor de reglas genérico: condiciones, prioridad, misión y versión de catálogo. Contexto mínimo para IA; la IA sugiere y explica, mientras el selector validado y las reglas aprobadas determinan la recomendación mostrada. Persistir progreso de acompañamiento separado de rango activo, historia de logros y permisos. Esas entidades son conceptuales, no tablas definitivas.

Si la IA falla, el selector de reglas debe poder proponer un siguiente paso válido; no se le permite improvisar permisos o XP. Un cambio de configuración financiera sugerido sigue requiriendo propuesta/confirmación cuando intervenga IA.

## Criterios de aceptación

| ID | Dado / cuando / entonces | Trazabilidad |
| --- | --- | --- |
| CA-GUIDE-01 | Dadas respuestas sintéticas distintas, el catálogo aprobado produce una configuración/recomendación pertinente y conserva las preguntas omitidas sin inventar respuestas. | RF-11.01/02/10 |
| CA-GUIDE-02 | Tras guardar, cerrar y volver con la misma identidad, se retoma la etapa y no se duplican entidades o movimientos previamente creados. | RF-11.02/06, RF-01.06 |
| CA-GUIDE-03 | Al cerrar una etapa se ofrecen continuar/terminar; cada opción conserva el mismo progreso completado. | RF-11.07 |
| CA-GUIDE-04 | Un usuario recién registrado con rango inicial puede abrir las herramientas necesarias autorizadas de sus finanzas sin esperar rango o semanas. | RF-11.08/09 |
| CA-GUIDE-05 | Un cambio sintético de obligaciones/objetivos reevalúa la misión conforme a reglas/versiones; no modifica rango o saldos por sí mismo. | RF-11.05/10 |
| CA-GUIDE-06 | Una sugerencia de IA que pide desbloquear permisos, cambiar XP o escribir un saldo se rechaza; al fallar IA existe recomendación declarativa válida. | RF-11.11, RF-05.10 |
| CA-GUIDE-07 | Una revisión sin movimientos puede completar la misión aprobada, sin exigir registrar gasto o ingreso ficticio; visibilidad social continúa privada. | RF-07.12, RF-08.08 |
| CA-GUIDE-08 | Medir los cuatro recorridos UX incluyendo aclaración/confirmación cuando apliquen; informar muestra, dispositivo y tiempos sin presentarlos como aprobados antes de medir. | RF-11.12 |

CA-GUIDE-01/05/07 requieren catálogo y reglas aprobadas antes de fijar resultados; los límites UX definitivos y la muestra siguen pendientes. Objetivos preliminares en [PRODUCT_VISION](../PRODUCT_VISION.md).

## Plan y decisiones pendientes

Después de plataforma/identidad: acordar catálogo pequeño y casos sintéticos → definir criterios/reglas → diseñar dashboard y etapas → implementar en cambios revisables cuando se autorice → probar accesibilidad, permisos, reanudación y ausencia de manipulación. DEC-09/11/16 fijan criterios, equilibrio y mockups; DEC-06/13 fijan memoria/privacidad. Sin dependencias adicionales aprobadas ni costos IA autorizados en esta etapa.
