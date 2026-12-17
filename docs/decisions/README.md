# Registro de decisiones — SDD-02B

Fecha: 2026-12-16. Fuente de aprobación: solicitud humana SDD-02B, que consolida SDD-01 y responde a [SDD-02](../SDD02_AUDIT.md). No se reescriben los informes históricos. Estado de implementación: ninguna funcionalidad o PoC ejecutada.

## Matriz vigente DEC-01 a DEC-17

CONFIRMED se refiere al producto/política indicado; no cierra sus parámetros pendientes ni valida tecnología. PROVISIONAL es propuesta técnica/candidata. PENDING especifica si falta aprobación humana o PoC. DEFERRED es fuera del hackathon. Los detalles se mantienen en documentos de dominio para evitar duplicar reglas.

| ID | Decisión aprobada o alcance vigente | Estado | Pendiente humano / técnico | Evidencia de salida |
| --- | --- | --- | --- | --- |
| DEC-01 | Evaluar Gen 3, Next.js/TypeScript, PostgreSQL administrado, Data API y módulo financiero de servidor; no arquitectura definitiva. | PENDING de PoC; preferencia técnica PROVISIONAL | Frontera SQL/RPC, versiones exactas, permisos, runtime y camino transaccional. | POC-01/02, VF-01 a VF-06 y revisión humana; [ARCHITECTURE](../ARCHITECTURE.md). |
| DEC-02 | Evaluar Better Auth, autenticación/sesión/recuperación y aislamiento, incluyendo bypass privilegiado de RLS. | PENDING de PoC | Método de acceso, contrato de sesión, grants/RLS y autorización de cada ruta. | Matriz A/B/anónimo y caminos privilegiados de POC-02. |
| DEC-03 | HNL/USD iniciales, moneda principal configurable, histórico original/tasas, cambio híbrido manual/automático confiable sin depender de fuente automática en MVP; decimal exacto sin Number. | CONFIRMED producto; NUMERIC/cadenas PROVISIONAL preferida | M-01 a M-08: precisión, redondeo, dirección, valoración, fuente/antigüedad; aprobación humana y VF-01. | [DATA_MODEL](../DATA_MODEL.md), oráculos y transporte exacto. |
| DEC-04 | Clases financieras diferenciadas, principal/interés/comisión, tarjetas/cuotas/cortes/pagos/flotantes, recurrencia automática/manual individual, conciliación, corrección y garantías transaccionales. | CONFIRMED requisitos; reglas detalladas PENDING | Calendarios y fórmulas bancarias conocidas, semántica de flotantes, recurrencia, orden de imputación, claves/versiones y resultados aprobados. | VF-02 a VF-06; no fórmulas bancarias inventadas. |
| DEC-05 | Horizontes estándar/personalizados, calendarios configurables, capacidad con liquidez/obligaciones/metas, simulaciones separadas, motor compartido y alertas preventivas. | CONFIRMED producto; fórmulas PENDING | Aprobar clasificación recibido/previsto/incierto y exclusión de inciertos; fórmula de capacidad/déficit, quincenas, frontera base/avanzado. | Ejemplos temporales y aceptación de RF-04; RF-04.08 sigue PROVISIONAL. |
| DEC-06 | IA reactiva/proactiva y acompañamiento personalizado; memoria estructurada editable/eliminable, consentimiento/contexto mínimo, propuesta inmutable/versionada/de uso único y confirmación explícita. | CONFIRMED política; Bedrock PROVISIONAL candidato | Modelo/región/presupuesto, duración de propuestas, retención/memoria y revocación en curso. | POC-03/04 y [SECURITY](../SECURITY.md); no vectores innecesarios. |
| DEC-07 | Canales manual/texto/voz/factura/API autenticada con motor común; sugerencias visibles/editables y aclaración solo de ambigüedad relevante. | CONFIRMED producto; integraciones específicas PENDING de PoC | Cliente/emisor/scopes/confirmación; diferenciar Gemini API y asistente móvil; Alexa/MCP no demostrados. | POC-07/06 y contrato común; no compatibilidad declarada sin evidencia. |
| DEC-08 | Evaluar transcripción/extracción por canal con preferencias/historial como sugerencias, nunca hechos automáticamente confirmados. | CONFIRMED flujo; proveedor/umbrales PROVISIONAL | Versiones, modelos/formatos/límites, corpus/objetivos y costo real. | POC-05/03/04; parámetros propuestos en cada plan. |
| DEC-09 | Rachas/XP/rangos/monedas; constancia/dominio, mínimo anual CEO, revisión sin movimientos, descenso/recuperación, historia/personalizaciones, protectores/descanso y avatar clay; sin manipulación. | CONFIRMED principios; equilibrio PENDING humano | XP, tiempos intermedios, cómputo del año, similitud de rangos, protección/descanso y recuperación. Tres niveles conservados; jerarquía SDD-01 PROVISIONAL. | Casos de equidad y reloj sintético; ningún número inventado como aprobado. |
| DEC-10 | Ligas de rangos similares, amigos/desafíos/metas grupales; privado por defecto, compartir solo con permiso específico, competir en hábitos; no custodia/transferencia. | CONFIRMED política/alcance; parámetros PENDING | Similitud/emparejamiento, puntuación/duración, permisos y revocación de campos; no elimina objetivo P1. | Pruebas de privacidad y progresión; Cuchumbos/precios colectivos DEFERRED. |
| DEC-11 | Dashboard adaptativo, experiencia premium/progresiva, paleta existente, responsive, WCAG 2.2 AA, animación moderada/reduced motion y derechos de activos. | CONFIRMED objetivo; visual final PENDING | Plus Jakarta Sans es candidata; aprobar tipografía, personaje, navegación y mockups. | [DESIGN_SYSTEM](../DESIGN_SYSTEM.md) y revisión accesible; no conformidad medida aún. |
| DEC-12 | Finanzas online, pantalla offline, sin finanzas privadas en caché SW; instalación/cámara/micrófono/sesión; notificaciones configurables con descanso. Registro offline aplazado. | CONFIRMED política; offline financiero DEFERRED | Dispositivos, canal de avisos/quiet hours y pruebas de caché/sesión; no proveedor seleccionado. | POC-05 y ausencia de escrituras offline. |
| DEC-13 | Facturas privadas temporales: borrar imagen al confirmar/cancelar/vencer, nunca original permanente; no credenciales/PAN/CVV/PIN; aislamiento, exportación/borrado y revocación externa; datos sintéticos. | CONFIRMED política; plazos/mecanismo PENDING | Aprobar T-IMG/T-DELETE y protección frente a cargas tardías/copias; auditoría, exportación y respaldos. | POC-04 y [SECURITY](../SECURITY.md); no asumir Lifecycle inmediato. |
| DEC-14 | GitHub/revisión/CI/CD, pruebas financieras/seguridad/aislamiento/accesibilidad/rendimiento, backups/restauración comprobables, monitoreo y no desplegar con pruebas críticas fallidas. | CONFIRMED política; herramientas PROVISIONAL | Vitest/Playwright candidatos, checks/objetivos, RPO/RTO, retención, responsables y planes cloud. | [TESTING](../TESTING.md), [OPERATIONS](../OPERATIONS.md); ningún workflow activo. |
| DEC-15 | Objetivo USD 0, máximo USD 10, local primero, cuotas gratis verificadas; sin planes de pago/recursos facturables sin autorización. Alertas USD 1/5/8 propuestas, no límites. | CONFIRMED política; alertas PROVISIONAL | Precios/créditos/cuotas/permisos efectivos, asignación por prueba y autorización concreta antes de cloud/cobros. | Preflight + costo observado; no inferir autorización de gasto del tope. |
| DEC-16 | Dedicación 4–6 h/día; objetivo P0+P1 completo; mínimo competitivo como contingencia; no reducir silenciosamente; reserva de entrega. RF-11 P0 prioritario. | CONFIRMED objetivo/capacidad; calendario PROVISIONAL | Profundidad detallada y activación de contingencia, prioridad/canales de alertas, catálogo de misiones y UX por validar. | [ROADMAP](../ROADMAP.md), SPEC-RF11 y revisión de hitos. |
| DEC-17 | Futuro freemium, publicidad no intrusiva/suscripción sin publicidad, personalizaciones y posible anuncio voluntario con recompensa; sin segmentación por finanzas. Nada de publicidad/cobros/pagos reales durante hackathon. | CONFIRMED límites; funcionalidades DEFERRED | Equilibrio de recompensas frente a no pay-to-win, proveedores/alcance de pagos futuros y privacidad publicitaria. | Especificación posterior; no custodia/transferencia sigue vigente. |

## Trazabilidad de evolución

| Referencia histórica | Situación SDD-01/02 | Consolidación humana SDD-02B |
| --- | --- | --- |
| C-01 | Arquitectura inicialmente sin selección/prioridades; luego stack provisional. | Stack aún provisional; P0/P1 conservado y RF-11 agregado, sin validación experimental. |
| C-02 | Skill v3 frente a plataforma Gen 3; CLI frente a MCP. | Distinción conservada. Versiones CLI/Node observadas no demuestran stack operativo. |
| C-03 | Free Tier interpretado como costo cero. | Objetivo 0, máximo 10, sin permiso implícito; precios/cuotas efectivos pendientes. |
| C-04 | Contexto completo frente a privacidad; registro rápido frente a confirmación. | Contexto mínimo y propuesta específica/inmutable/versionada/única aprobados. |
| C-05 | CEO anual frente a demo temprana. | Mínimo anual conservado; reglas/calendario pendientes y pruebas sintéticas. |
| C-06 | Comunidad P1 frente a estabilidad P0. | Objetivo completo con 4–6 h/día y contingencia explícita; no mover P1 a P2. |
| C-07 | Metas grupales frente a exposición de riqueza. | Privado por defecto y autorización específica; métricas siguen basadas en hábitos. |
| C-08 | Pagos futuros frente a no custodia. | No custodia/transferencia ampliado como límite; pagos reales fuera del hackathon. |
| C-09 | Alertas y simulaciones base/avanzadas sin frontera. | Alertas preventivas/proactividad aprobadas funcionalmente; prioridad/canal y fórmulas aún pendientes. |
| C-10 | Descenso por inactividad frente a emergencia. | Protectores y descanso aprobados como mecanismos; equilibrio/valores pendientes. |
| C-11 | Stack descrito sin pruebas. | DEC-01/02 no se cierran. Docker/Finch ausentes en PATH son bloqueo de la ruta local observado. |

La preferencia decimal exacta/NUMERIC/cadenas no se convierte en esquema aprobado. La clasificación de ingresos inciertos, los plazos de imágenes, el equilibrio XP y la tipografía siguen sin aprobación definitiva.

## Próximas aprobaciones, sin volver a pedir lo ya aprobado

- Ejecución de POC-01 local y habilitación/instalación del runtime permitido y dependencias; SDD-02B solo prepara documentación.
- Fase cloud, recursos, despliegues e inferencias con parámetros, costo y autorización específica; el máximo USD 10 no los autoriza.
- Parámetros M-01 a M-08 antes de pruebas monetarias que dependan de ellos; transporte exacto simple puede explorarse por separado.
- T-IMG/T-DELETE y mecanismo de eliminación antes de POC-04; modelo/región/corpus antes de POC-03.
- Catálogo de misiones/reglas, rangos/XP/descanso, mockups y profundidad/contingencia antes de implementar cada dominio.

## ADR e historial

[ADR-0001](ADR-0001-provisional-architecture.md) conserva selección provisional. [SDD01_REPORT](../SDD01_REPORT.md) y [SDD02_AUDIT](../SDD02_AUDIT.md) se mantienen íntegros y se leen como instantáneas, no como matriz vigente de pendientes. Nuevos ADR usan [plantilla](../templates/ADR.md), sin afirmar aprobación humana o pruebas no ocurridas.
