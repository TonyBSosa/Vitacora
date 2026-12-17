# SDD-02 — Auditoría de la fundación documental

Fecha de corte: **2026-12-16**. Repositorio: `D:/Vitacora`. Rama: `main`.

**Veredicto: REQUIERE CORRECCIONES antes de aprobar la fundación como base ejecutable e iniciar las PoC.** La visión y la clasificación del alcance son utilizables; los contratos financieros, la frontera de autorización, los criterios de salida y el plan de entrega necesitan decisiones concretas. Este informe recomienda cambios, pero no los aplica ni modifica decisiones existentes.

## 1. Resumen ejecutivo

Se revisaron los **28 documentos Markdown existentes**, LICENSE y los cinco archivos de diagnóstico/scripts: **35 archivos** en total, excluyendo los metadatos internos de Git. Se revisaron los 73 subrequisitos funcionales individualmente, las 17 decisiones, los 11 riesgos y las siete PoC. El inventario funcional tiene IDs únicos y 126 referencias locales válidas. Estas comprobaciones estructurales no demuestran suficiencia de requisitos o aceptación.

Conclusiones principales:

1. **No hay una arquitectura imposible por definición.** Las fuentes oficiales actuales describen Gen 3 con PostgreSQL administrado, Better Auth y Data API. La duda principal pasa a ser compatibilidad efectiva, configuración y límites en este proyecto, no la existencia de esos componentes.
2. **El núcleo financiero todavía no tiene un contrato ejecutable.** Repetir cálculos consistentemente no prueba exactitud. Falta fijar redondeo, conversión, operaciones de tarjeta, correcciones, concurrencia e idempotencia con resultados esperados independientes de la IA.
3. **RLS no protege automáticamente todas las rutas.** Es indispensable decidir cómo se autorizan las conexiones SQL/administrativas y cómo se impiden escrituras directas que omitan confirmación y reglas de negocio.
4. **El repositorio no está listo para un primer commit público indiscriminado.** Un diagnóstico contiene un identificador de cuenta AWS; otros archivos revelan detalles locales. No se detectaron valores de claves de acceso, tokens reconocibles o claves privadas en la inspección efectuada. Identificador de cuenta no equivale a credencial comprometida.
5. **P0 completo es de alto riesgo y P0+P1 completo no es un compromiso defendible con la evidencia disponible.** Entre el 16 de diciembre y el 15 de enero hay 30 días naturales entre fechas; no equivalen a 30 jornadas disponibles. No se conocen horas, experiencia ni disponibilidad humana. Se propone un mínimo competitivo y un objetivo completo, sujetos a aprobación.
6. **Las PoC son buenos esquemas iniciales, pero no están listas para ejecución.** Falta una puerta financiera transaccional, umbrales acordados, corpus y versiones concretas, límites de gasto y pruebas de rutas privilegiadas. No hace falta completar los detalles de P2 para comenzar validaciones acotadas una vez corregidos sus bloqueos.

No se ejecutó ninguna PoC, prueba de aplicación, instalación, comando AWS ni acceso autenticado a servicios remotos. Ninguna capacidad del producto fue verificada experimentalmente. Se usó la skill local `aws-amplify` como referencia técnica y se contrastaron sus puntos relevantes con documentación oficial pública.

## 2. Método, evidencia y límites

### 2.1 Documentos inspeccionados

- Raíz: [AGENTS](../AGENTS.md), [README](../README.md), [LICENSE](../LICENSE), [informe histórico de AWS MCP](../INFORME-AWS-MCP.md).
- Documentación: [índice](README.md), [informe SDD-01](SDD01_REPORT.md), [visión](PRODUCT_VISION.md), [requisitos](REQUIREMENTS.md), [hackathon](HACKATHON.md), [arquitectura](ARCHITECTURE.md), [datos](DATA_MODEL.md), [diseño](DESIGN_SYSTEM.md), [seguridad](SECURITY.md), [pruebas](TESTING.md), [operación](OPERATIONS.md) y [roadmap](ROADMAP.md).
- [Índice de especificaciones](specs/README.md), siete planes POC-01 a POC-07, [decisiones](decisions/README.md), [ADR-0001](decisions/ADR-0001-provisional-architecture.md) y cuatro plantillas de `templates/`.
- Cinco archivos de `.codex-diagnostics/`, leídos sin ejecutar sus scripts; valores identificativos se omiten de este informe.

### 2.2 Niveles de evidencia

| Etiqueta | Significado en esta auditoría |
| --- | --- |
| LOCAL | Contenido, estructura, metadatos Git o resultado de inspección de archivos observados en esta revisión. |
| DOCUMENTADO | Capacidad o límite descrito por una fuente oficial consultada; no implica disponibilidad o permiso en esta cuenta. |
| HISTÓRICO | Resultado que el informe/diagnóstico previo registra; no reejecutado ni certificado como vigente. |
| RECOMENDACIÓN | Juicio o alternativa del auditor; no requisito nuevo ni decisión aprobada. |
| NO VERIFICADO | Requiere comprobación futura autorizada o información humana ausente. |

Las severidades califican riesgos de diseño y preparación. Al no existir aplicación, no se afirma que se haya explotado una vulnerabilidad ni que haya saldos reales incorrectos. Las estimaciones son de planificación, no mediciones de productividad. La revisión es una reevaluación del material existente, no una certificación externa de seguridad.

## 3. Hallazgos por severidad

### 3.1 Críticos: bloquean el núcleo financiero o su autorización

| ID | Evidencia y hallazgo | Consecuencia | Corrección recomendada y puerta de salida |
| --- | --- | --- | --- |
| AUD-C01 | RF-03, DATA_MODEL y CA-FIN remiten las reglas a DEC-03/04/05; no hay ejemplos con importes/resultados aprobados ni prueba transaccional concreta. | Un cálculo determinista puede ser consistentemente incorrecto; transferencia, tarjeta o conciliación pueden duplicar o perder valor. | Aprobar un contrato monetario mínimo y probar precisión de extremo a extremo, fallo parcial, concurrencia y reintento antes de escribir el dominio financiero. No exige terminar todas las proyecciones avanzadas. |
| AUD-C02 | ARCHITECTURE deja abiertas tres vías de acceso y POC-02 habla de evaluar RLS; la documentación oficial distingue acceso de usuario y acceso privilegiado. | Rutas administrativas o escrituras directas pueden eludir aislamiento, confirmación y reglas aunque el login funcione. | Elegir un único camino de comandos financieros, impedir caminos alternativos no controlados y ampliar POC-02 a propietarios falsificados, tablas relacionadas, SQL administrativo y acceso directo a la Data API. Evidencia requerida en nube y local. |

Ambos son bloqueantes de diseño, no vulnerabilidades de una implementación inexistente. Base técnica de AUD-C02 y alternativas en la sección 5.

### 3.2 Altos

| ID | Evidencia y hallazgo | Recomendación |
| --- | --- | --- |
| AUD-H01 | `.gitignore` ausente; `validation-results.json` contiene un identificador AWS y metadatos del rol. Los otros diagnósticos/informe incluyen rutas personales y configuración del equipo. | Excluir diagnósticos privados y sanear el informe público antes del primer commit; no publicar con una selección indiscriminada de archivos. Sección 9. |
| AUD-H02 | Las siete PoC no incluyen una puerta financiera explícita; varios criterios se limitan a registrar información y mantienen parámetros decisivos PENDING. | Añadir la validación financiera dentro del alcance futuro de POC-01/02, con criterios aprobados; completar cada PoC justo antes de ejecutarla, no todas simultáneamente. |
| AUD-H03 | ROADMAP no contiene fechas ni capacidad; P0 incluye múltiples medios de captura, instrumentos financieros, proyecciones y progresión; P1 añade varias relaciones sociales. | Aprobar profundidad y capacidad, límite de investigación y congelamiento de funcionalidades. Reservar pruebas, seguridad, diseño y materiales. Sección 8. |
| AUD-H04 | Consentimiento/revocación está aprobado, pero no su vínculo con propuestas pendientes, trabajos en curso, caché o confirmación externa. | Diseñar propuesta vinculada al propietario, contenido/versión y confirmación de un solo uso; comprobar permiso nuevamente al confirmar. Se trata de diseño recomendado, no mecanismo ya seleccionado. |
| AUD-H05 | PWA/voz no tiene matriz objetivo ni alternativa de transcripción elegida. Capturar audio no demuestra transcribirlo. | Probar pronto navegador/dispositivo/idioma; distinguir permiso, captura, transcripción y extracción. Limitar caché a recursos no sensibles como opción inicial para aprobación. |
| AUD-H06 | OPERATIONS no concreta recuperación y disponibilidad en Basic, y no hay presupuesto operativo de servicios externos. | Verificar pausas/límites del plan, respaldo y recuperación compatibles, monitoreo y costos hasta terminar evaluación, no solo hasta el 15 de enero. |
| AUD-H07 | RF-06.05, POC-06/07 no definen el emisor de autorización para terceros. Login administrado y servidor OAuth para clientes externos son funciones diferentes. | Acordar primero identidad/scopes/confirmación para API externa. No asumir que una sesión de Better Auth habilita por sí sola vinculación Alexa o autorización MCP. |

### 3.3 Medios

| ID | Evidencia y hallazgo | Recomendación |
| --- | --- | --- |
| AUD-M01 | Existen solapamientos funcionales RF-05/RF-06 y onboarding/gestión; IDs únicos no equivalen a comportamientos distintos. | Definir una especificación compartida por flujo y enlazar varios requisitos; evitar implementar extractores o altas duplicadas. |
| AUD-M02 | RF-07.07/08 y descenso/recuperación dependen de conceptos no medibles; no penalizar emergencias puede entrar en tensión con pérdida de rango. | Aprobar actividad significativa, zona horaria, tolerancia y recuperación mediante casos sintéticos. No inferir hábitos a partir del número de transacciones o montos. |
| AUD-M03 | Paleta/dirección están aprobadas, pero tipografía, personaje, componentes y accesibilidad no tienen puerta de decisión. | Resolver dirección visual al inicio y desarrollar estados reales de captura/error; no dejar calidad visual para el último día. |
| AUD-M04 | Borrado, auditoría, retención y respaldos siguen abiertos; las facturas pueden incluir datos que el usuario no pretendía compartir. | Definir política mínima por tipo de dato, borrado y acceso a objetos; no guardar audio o documento original sin necesidad definida. |
| AUD-M05 | Alertas carecen de prioridad; simulaciones básicas/avanzadas y personalización/atuendos no tienen frontera. | Resolver DEC-05/09/16 para impedir expansión silenciosa de P0. Alertas no equivalen a disponibilidad de jobs o push ya resuelta. |
| AUD-M06 | HACKATHON resume requisitos técnicos, pero no hace operativa la elegibilidad/originalidad ni acceso de jueces a un producto con login. | Añadir posteriormente una revisión humana de elegibilidad/originalidad y un recorrido público sintético o instrucciones de evaluación verificadas. No abrir datos privados para facilitar evaluación. |

### 3.4 Bajos

| ID | Evidencia y hallazgo | Recomendación |
| --- | --- | --- |
| AUD-L01 | Los subrequisitos agrupan varios comportamientos y las referencias abreviadas como RF-05.01/04 no son una matriz automática de cobertura. | Mantener IDs actuales y añadir criterios por comportamiento sin renumerar; una tabla de cobertura basta, sin herramientas nuevas. |
| AUD-L02 | Los estados aprobados remiten a la solicitud SDD-01, sin historial versionado porque no hay commits. | En una etapa autorizada, registrar aprobación/fecha de decisiones y la revisión exacta. CONFIRMED es aprobación humana, no validación de usuarios ni tecnología. |
| AUD-L03 | Scripts locales tienen rutas personales y una dependencia `@latest`; uno modifica configuración global y otro vuelve a almacenar identidad AWS. | Mantenerlos fuera del producto público; no reutilizarlos como instalación o validación general. No se ejecutaron en esta auditoría. |

## 4. Auditoría individual de los 73 subrequisitos

Fuente de alcance: [REQUIREMENTS](REQUIREMENTS.md). Los siguientes son hallazgos y propuestas de aceptación; **no cambian prioridad, estado ni texto aprobado**. P2 se revisa por coherencia y límites, sin exigir diseño de implementación ahora. La columna de decisión muestra dónde resolver cada detalle.

### 4.1 RF-01 — Identidad y onboarding (6)

| ID | Evaluación y aceptación que falta | Dependencia / decisión |
| --- | --- | --- |
| RF-01.01 | Agrupa registro, sesión y perfil; faltan duplicidad de email, recuperación, expiración y perfil propio. No basta probar login positivo. | POC-02; DEC-02. |
| RF-01.02 | Cambiar moneda principal puede alterar visualización, no hechos originales. Definir objetivos y efecto de cambio con cuentas ya existentes. | RF-02.10/03.02; DEC-03/16. |
| RF-01.03 | Riesgo de duplicar saldos/deudas al repetir onboarding o cargar un ingreso previsto como movimiento ocurrido. Separar estado inicial, obligación y transacción. | RF-02.01/04/06; DEC-04/16. |
| RF-01.04 | Opcional está claro; cuestionario, omisión, privacidad del resultado y efecto en recomendaciones no están definidos. No bloquear P0 por completarlo. | DEC-06/16. |
| RF-01.05 | «Amigable», «conversacional» y «sin sobrecarga» no son criterios observables. Proponer recorrido guiado corto con validación de uso, no un agente autónomo por pantalla. | Diseño; DEC-11/16. |
| RF-01.06 | CA-UX-01 ayuda; faltan guardado fallido, sesión vencida y reanudación entre dispositivos sin duplicar entidades financieras. | RF-01.03, POC-02; DEC-16. |

### 4.2 RF-02 — Gestión financiera (10)

| ID | Evaluación y aceptación que falta | Dependencia / decisión |
| --- | --- | --- |
| RF-02.01 | Definir saldo inicial y disponible, tipo/moneda, cierre y corrección. Ahorro puede ser cuenta o meta: evitar contar el mismo dinero dos veces. | RF-02.07/08; DEC-03/04. |
| RF-02.02 | Faltan fecha efectiva, importe/signo, categoría y edición. Un ingreso de préstamo o transferencia no debe convertirse por defecto en ingreso económico. | RF-03; DEC-04. |
| RF-02.03 | «Gestionar tarjetas» no fija ciclo, cierre, pago mínimo, saldo pendiente, intereses, devolución o cuotas. Aprobar profundidad sin inventar cálculo bancario. | RF-03.06; DEC-04. |
| RF-02.04 | Préstamos/cuotas requieren separar desembolso, principal, interés, vencimiento y pagos parciales. No prometer amortización automática no especificada. | RF-04; DEC-04/05. |
| RF-02.05 | Falta operación atómica entre cuentas del mismo propietario y tratamiento de monedas/comisiones. Probar fallo entre débitos/créditos y reintento. | RF-03.05/07; DEC-03/04. |
| RF-02.06 | «Recurrente» puede ser plantilla, previsión o contabilización automática. Faltan fin de mes, excepciones, omisión y ejecución una vez por período. | RF-03.03/04, RF-04; DEC-04. |
| RF-02.07 | Presupuesto y meta son conceptos distintos; faltan período, moneda y asignación. Ahorrar como transferencia no es gasto y una meta no es una cuenta adicional. | RF-02.01/05; DEC-04/05. |
| RF-02.08 | Falta distinguir ajuste de saldo, movimiento omitido y corrección histórica; fecha del saldo observado y auditoría son indispensables. | RF-03.08; DEC-04/13. |
| RF-02.09 | Falta política de corrección/borrado, efectos en períodos, metas y progresión; probar edición concurrente. No necesita event sourcing para ser trazable. | RF-03.08, RF-07; DEC-04. |
| RF-02.10 | «Multidivisa» no define conjunto de monedas, conversiones, redondeo ni valoración histórica. Proponer conjunto inicial acotado con tasas explícitas y conservar originales. | RF-01.02, RF-03.02; DEC-03. |

### 4.3 RF-03 — Precisión financiera (9)

| ID | Evaluación y aceptación que falta | Dependencia / decisión |
| --- | --- | --- |
| RF-03.01 | Regla correcta; falta comprobar representación exacta en entrada, JSON/SDK, TypeScript, SQL y salida. `numeric` en SQL no prueba exactitud en el cliente. | DEC-03; puerta financiera propuesta. |
| RF-03.02 | Conservar tasa no define dirección, fuente, instante, precisión ni moneda de valoración. Faltan casos con división no exacta y cambio posterior de tasa. | DEC-03. |
| RF-03.03 | Probar que recurrencias, escenarios y propuestas no confirmadas no alteran saldos reales. Es un invariante compartido, no tres implementaciones separadas. | RF-02.06, RF-04/05; DEC-04/05. |
| RF-03.04 | Faltan clave de idempotencia por usuario/operación, ventana y respuesta a mismo identificador con distinto contenido. Similitud no debe borrar dos compras legítimas. | API/IA/facturas; DEC-04/07. |
| RF-03.05 | Falta decidir comisiones y conversión; no sumar importes de monedas distintas para demostrar conservación. | RF-02.05; DEC-03/04. |
| RF-03.06 | CA-FIN-06 cubre compra/pago básico, no devolución, intereses, pago parcial o transferencia a tarjeta. Definir clasificación de cada caso. | RF-02.03; DEC-04. |
| RF-03.07 | Falta límite de la transacción, control concurrente, rollback y reintento después de timeout con resultado desconocido. Varias llamadas HTTP no prueban atomicidad conjunta. | DEC-01/04; POC-01/02 ampliadas. |
| RF-03.08 | Falta autor, instante, motivo y antes/después mínimos del cambio; conflicto con borrado/retención debe resolverse explícitamente. | RF-02.09; DEC-13. |
| RF-03.09 | CA-FIN-01 solo repite resultados: necesita oráculo calculado independientemente. Separar hechos, valoración, escenario y recomendación de IA. | RF-04/05; DEC-03/05. |

### 4.4 RF-04 — Proyecciones (5)

| ID | Evaluación y aceptación que falta | Dependencia / decisión |
| --- | --- | --- |
| RF-04.01 | Quincenal puede ser cada 14/15 días o dos cortes mensuales; definir calendario/zona y horizontes con pocos datos. | Recurrencias; DEC-04/05. |
| RF-04.02 | «Capacidad diaria» carece de fórmula y prioridades entre obligaciones. Distinguir estimación prudente de dinero garantizado; manejo de déficit pendiente. | RF-02.04/06/07; DEC-05. |
| RF-04.03 | Frontera básica/avanzada abierta. Un motor de escenarios compartido debe atender UI e IA sin crear movimientos reales. | RF-05.04; DEC-05/16. |
| RF-04.04 | No hay modelo de ahorro/deuda ni tratamiento de principal/interés o tasa variable. Evitar proyecciones aparentemente precisas sin supuestos completos. | RF-02.04/07; DEC-04/05. |
| RF-04.05 | Exigir visualización de supuestos, fecha base y ausencia de datos; CA-FIN-03 cubre separación, no comprensión de resultados. | Diseño; DEC-05/16. |

### 4.5 RF-05 — IA (8)

| ID | Evaluación y aceptación que falta | Dependencia / decisión |
| --- | --- | --- |
| RF-05.01 | Consulta e interpretación son dos flujos; compartir interpretación con RF-06.02 y autorización con POC-02. No calcular saldos desde un prompt. | RF-03.09; DEC-06/08. |
| RF-05.02 | Solapa clasificación/facturas con RF-06.03; definir un extractor con corrección humana y catálogo de categorías. | POC-04; DEC-08. |
| RF-05.03 | Educación contextual P1: definir fuentes, estilo y límites; diferenciar explicación de recomendación personalizada y no inventar aprendizaje medido. | RF-01.04; DEC-06/16. |
| RF-05.04 | Es acceso conversacional al motor RF-04, no otro calculador. Probar mismos parámetros/resultados en ambos canales. | DEC-05. |
| RF-05.05 | «Riesgo» y «recomendación» no tienen catálogo, evidencia ni tratamiento de falsos positivos. Evitar consejo que premie recortar necesidades. | Visión; DEC-05/06/16. |
| RF-05.06 | Prioridad, canal, calendario, silencio y consentimiento no definidos; requiere infraestructura si es proactiva fuera de sesión. No asumir cron incluido. | DEC-14/16. |
| RF-05.07 | Falta separar autorización general de datos mínimos por consulta; revocación debe cubrir contexto almacenado y nuevas operaciones. | RNF-02; DEC-06/13. |
| RF-05.08 | Confirmación puede ser sustituida o repetida si no queda ligada a usuario/contenido/versión. Debe aplicar a cada canal y a toda modificación de IA, no solo altas. | RF-06.04/05; DEC-06/07. |

### 4.6 RF-06 — Registro e integraciones (8)

| ID | Evaluación y aceptación que falta | Dependencia / decisión |
| --- | --- | --- |
| RF-06.01 | «Rápido» no es medible; fijar flujo y campos mínimos, teclado móvil y guardado fallido. No exigir una transacción diaria para premiar constancia. | RF-02.02/07.07; DEC-11/16. |
| RF-06.02 | Agrupa texto y voz; voz requiere captura y transcripción, no solo LLM. Montos hablados ambiguos necesitan aclaración. | POC-03/05; DEC-08. |
| RF-06.03 | Productos «cuando sea posible» no define suficiencia. La extracción total y los ítems pueden discrepar; evitar sumar un gasto por factura y otro por producto. | RF-03.04; POC-04; DEC-08. |
| RF-06.04 | Confirmación por ambigüedad y confirmación universal de cambios de IA se complementan; especificar pasos sin hacerlas mutuamente excluyentes. | RF-05.08; DEC-06/07. |
| RF-06.05 | Falta contrato de autenticación de terceros, scopes, idempotencia, límites, revocación y confirmación. Un endpoint con cookie de la web no prueba API externa. | POC-02/07; DEC-02/07. |
| RF-06.06 | Investigación no es funcionalidad integrada. Definir Gemini API frente al asistente consumidor móvil/web; disponibilidad de la primera no prueba la segunda. | DEC-07; sección 5. |
| RF-06.07 | Correctamente condicional; falta definir dispositivo/locale, account linking, verificación de solicitudes y confirmación en hogar compartido. | POC-06; DEC-07. |
| RF-06.08 | Correctamente posible; fijar cliente, transporte, versión y autorización. REST funcional no obliga a introducir MCP para toda escritura. | POC-07; DEC-07. |

### 4.7 RF-07 — Gamificación (10)

| ID | Evaluación y aceptación que falta | Dependencia / decisión |
| --- | --- | --- |
| RF-07.01 | Definir actividad significativa, zona del día, racha y XP sin contar transacciones. Probar revisar/conciliar sin gasto nuevo como conducta candidata. | RF-07.07; DEC-09. |
| RF-07.02 | Tres niveles aprobados; faltan transición y relación con rango activo/histórico. No necesitan un motor genérico de reglas. | RF-07.10; DEC-09. |
| RF-07.03 | Jerarquía explícitamente provisional: no presentar nombres como validación de producto ni cerrar reglas a partir de ellos. | DEC-09. |
| RF-07.04 | Mínimo anual confirmado por instrucción humana, no por uso real. Definir año/constancia y probar con reloj sintético; no adelantar CEO para la demo. | DEC-09. |
| RF-07.05 | Personalización P0 y atuendos P1 requieren frontera. Proponer personaje clay original prerenderizado con opciones, sin exigir motor 3D en tiempo real. | DEC-09/11. |
| RF-07.06 | Falta economía virtual, concesión única, gasto/reembolso y resistencia a reintentos. No vincular moneda a dinero real antes del hackathon. | RF-10.06; DEC-09. |
| RF-07.07 | Principio confirmado, pero puntuación no definida. Probar que riqueza y registros repetidos no dan ventaja y que el avance es relativo. | RF-08.06; DEC-09/10. |
| RF-07.08 | No penalizar emergencias requiere regla operativa sin recolectar pruebas personales sensibles. Pay-to-win prohibido no autoriza excepciones futuras. | RF-07.09, RF-10.04; DEC-09. |
| RF-07.09 | Inactividad prolongada/descenso gradual indefinidos; accesibilidad, ausencia o emergencias pueden generar castigo injusto. Conservar adquisiciones/historia comprobablemente. | RF-07.08/10; DEC-09. |
| RF-07.10 | Recuperación acelerada puede explotarse con abandono/reingreso. Definir límites, validación de actualización e historia separada sin penalizar gasto. | DEC-09. |

### 4.8 RF-08 — Comunidad (7)

| ID | Evaluación y aceptación que falta | Dependencia / decisión |
| --- | --- | --- |
| RF-08.01 | Definir campos públicos, valor por defecto, bloqueo y cambio de privacidad. No reutilizar el perfil financiero como perfil social. | RF-01.01, RNF-02; DEC-10/13. |
| RF-08.02 | Emparejar aleatoriamente por rango requiere duración/cupos, pocos participantes y cambios de rango. Polling basta como alternativa a realtime. | RF-07.02/03; DEC-09/10. |
| RF-08.03 | Amistades y challenges agrupan invitación, aceptación, cancelación y puntuación; falta control de membresía y abuso. | RF-08.01/06; DEC-10. |
| RF-08.04 | Meta monetaria grupal no implica cuenta compartida o custodia. Definir quién aporta información y cómo mostrar avance sin revelar saldos. | RF-02.07, RF-08.05; DEC-10. |
| RF-08.05 | «Autorizado» debe definir actor, objeto, revocación y agregación. Progreso autorizado no es permiso permanente para ver su origen financiero. | RF-08.07; DEC-10/13. |
| RF-08.06 | Solapa intencionalmente RF-07.07; usar la misma regla de hábitos para evitar dos puntuaciones contradictorias. | DEC-09/10. |
| RF-08.07 | CA-SOC-01 necesita pruebas negativas por campo y miembro no autorizado; vistas/agregados pueden filtrar aunque las tablas individuales estén protegidas. | POC-02 ampliada; DEC-10/13. |

### 4.9 RF-09 — Cuchumbos (4, P2)

| ID | Evaluación y aceptación que falta | Dependencia / decisión |
| --- | --- | --- |
| RF-09.01 | Coherente como P2; reglas de turnos, sustituciones e impago pendientes. No son bloqueantes del hackathon. | Diseño posterior; DEC-17. |
| RF-09.02 | Distinguir registro declarado y aportación verificada; recordatorio requiere canal y consentimiento. | RF-09.03; decisiones posteriores. |
| RF-09.03 | Responsable autorizado, controversia, revocación y privacidad del comprobante por definir; lectura IA no valida pago. | RF-09.04; DEC-13/17. |
| RF-09.04 | Límite confirmado y compatible con registro manual; futura integración de pagos no puede cambiarlo implícitamente. | RF-10.05; DEC-17. |

### 4.10 RF-10 — Futuro (6, P2)

| ID | Evaluación y aceptación que falta | Dependencia / decisión |
| --- | --- | --- |
| RF-10.01 | «Anonimizado» requiere metodología; productos, unidad, tienda/fecha y calidad afectan comparación. P2, no construir inteligencia colectiva ahora. | RF-06.03; futura privacidad y modelo de datos. |
| RF-10.02 | Solapa el objetivo grupal solo en colaboración, no en permisos: pareja no equivale a acceso completo. Definir autoridad y separación futura. | RF-08.04/05; diseño P2. |
| RF-10.03 | Integraciones adicionales no son Gemini/Alexa ya priorizadas; evitar reclasificar esas investigaciones como P2 por este texto amplio. | RF-06.06/07/08; DEC-07. |
| RF-10.04 | Suscripciones y accesorios no autorizan pay-to-win; pagos, derechos de uso y cancelación requieren futuro diseño propio. | RF-07.08, RF-10.06; DEC-17. |
| RF-10.05 | «Integración de pagos» es ambigua: cobrar suscripción y transferir ahorro son alcances distintos. Mantener P2 y no custodia hasta resolverlo. | RF-09.04; DEC-17. |
| RF-10.06 | Aunque el grupo sea DEFERRED, la prohibición de monetización anticipada y pay-to-win opera ya; no posponer la restricción junto con la funcionalidad. | Visión y RF-07.08. |

### 4.11 Duplicación, dependencias y aprobación

No se encontraron IDs duplicados ni contradicción textual que autorice eliminar un requisito. Sí hay **solapamientos de comportamiento**: RF-05.01/02 con RF-06.02/03, RF-04.03 con RF-05.04, RF-01.03 con altas de RF-02 y RF-07.07 con RF-08.06. Deben converger en componentes/especificaciones compartidos. Las tensiones registradas en SDD-01 siguen abiertas; AUD-C/H identifican cuáles bloquean ejecución.

CONFIRMED cuenta con evidencia de mandato humano en la solicitud SDD-01 para propósito, prioridades, marca, límites de IA y reglas de producto. **No hay evidencia suficiente para llamar confirmado al ajuste al mercado, a la exactitud de fórmulas aún inexistentes, a una capacidad de entrega P0+P1 o a compatibilidad técnica experimental.** La documentación generalmente evita esas afirmaciones; conservar esa distinción. La jerarquía y el stack están correctamente marcados como provisionales. Las adiciones de esta auditoría son recomendaciones, nunca aprobaciones tácitas.

Dependencia dominante: identidad/propiedad → contrato monetario/operación atómica → movimiento confirmado → saldos → proyecciones y metas → consulta IA y progresión → progreso social autorizado. Diseño visual acompaña desde el inicio. Cámara y transcripción pueden investigarse temprano con datos sintéticos sin esperar la comunidad. P2 no pertenece al camino crítico.

## 5. Auditoría tecnológica y alternativas

Las fuentes siguientes se consultaron el **2026-12-16**. Las capacidades se consideran DOCUMENTADAS; funcionamiento en el equipo/cuenta sigue NO VERIFICADO. No se seleccionaron ni instalaron versiones.

### 5.1 Gen 3, framework y entorno local

Gen 3 está descrito oficialmente como hosting, PostgreSQL, Better Auth administrado y API PostgREST-compatible. Por ello no hace falta desplegar otra base de datos ni otro servidor Better Auth como hipótesis inicial. El ciclo local usa contenedores. Esto reduce componentes, pero no verifica permisos, versiones ni configuración de Vitácora. [AWS: backend](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-backend.html).

La guía actual de Gen 3 admite Next.js desde 15.5.15, recomienda 16.2 o posterior y sitúa el código de servidor en Node.js 24; Ohio figura entre las regiones SSR. No extrapolar los límites de documentación de Amplify Hosting anterior a Gen 3. **Recomendación:** fijar una combinación compatible concreta y su adaptador en POC-01, incluyendo route handlers, build y SSR de sesión; no elegir «latest» sin probar. [AWS: compatibilidad SSR Gen 3](https://docs.aws.amazon.com/amplify/latest/userguide/ssr-supported-features.html).

Docker o Finch forman parte del backend local documentado, no una dependencia ornamental. La instalación/ejecución efectiva en Windows y sus controles de seguridad no se comprobó. No resolver una dificultad local construyendo un contenedor de producción propio por defecto. El bloqueo del AWS MCP no impide por definición el uso directo de CLI; tampoco certifica que CLI/Docker estén listos. [AWS: desarrollo local](https://docs.aws.amazon.com/amplify/latest/userguide/backend-local.html), [AWS: runtimes](https://docs.aws.amazon.com/amplify/latest/userguide/backend-local-runtimes.html).

### 5.2 Identidad, RLS y escrituras financieras

Better Auth está operado por Amplify; tiene acceso por email, sesiones, opciones sociales y UI administrada. No instalar una segunda instancia para suplir una duda ya resuelta documentalmente. El método de acceso, SSR, expiración y autorización real requieren POC-02. Conectar un proveedor OAuth para login no demuestra que el backend sea emisor OAuth para Alexa/MCP. [AWS: Auth](https://docs.aws.amazon.com/amplify/latest/userguide/backend-auth.html).

La Data API de usuario aplica grants y RLS. Nuevas tablas están protegidas por defecto, pero exigen políticas/grants explícitos para los accesos deseados; probar como dueño, otro usuario y anónimo. «Evaluar RLS» debe significar diseñar/probar sus políticas cuando se expongan tablas privadas. Una política que solo exige estar autenticado no aísla propietarios. [AWS: seguridad de datos](https://docs.aws.amazon.com/amplify/latest/userguide/backend-rls.html).

El acceso SQL conecta como `amplify_admin` y omite RLS; una llamada Data API firmada con credenciales AWS también puede obtener acceso total. **Estar en servidor no equivale a autorización por usuario.** Cada ruta privilegiada necesita identidad validada, restricciones de propietario, acceso a relaciones y pruebas negativas. No aceptar una consulta SQL administrativa como prueba de RLS. [AWS: conexiones y roles](https://docs.aws.amazon.com/amplify/latest/userguide/backend-database-connect.html).

La Data API expone tablas y funciones, admite RPC y no ofrece GraphQL ni suscripciones realtime administradas. Las funciones permiten concentrar una operación, pero su seguridad depende de privilegios, identidad y grants; una función `security definer` omite RLS y no debe usarse como remedio genérico. [AWS: Data API](https://docs.aws.amazon.com/amplify/latest/userguide/backend-data-api.html), [AWS: RPC](https://docs.aws.amazon.com/amplify/latest/userguide/backend-data-api-rpc.html).

**Alternativas para DEC-01, todavía no seleccionadas:**

| Alternativa | Ventaja | Riesgo y condición |
| --- | --- | --- |
| A. Un módulo financiero en Next.js y una transacción SQL por comando; tablas financieras sin escrituras directas concedidas al cliente. | Reutiliza TypeScript y una sola app; facilita pruebas unitarias y transacciones compuestas. Recomendación inicial para evaluar, por velocidad. | La conexión administrativa no tiene aislamiento RLS efectivo: el servidor debe verificar propietario de todas las entidades y permisos. Aceptar solo con pruebas negativas local/nube y validación de sesión real. |
| B. Funciones SQL/RPC como frontera de comandos, consultadas en contexto del usuario. | Concentra atomicidad cerca de los datos y puede reducir llamadas. | Debe resolver privilegios sin permitir mutaciones equivalentes por tablas. `security invoker` no elimina permisos necesarios; un `definer` excepcional exige checks de identidad y revisión estricta. Evitar mantener dos motores financieros contradictorios en SQL y TypeScript. |
| C. BFF y Data API con operaciones compuestas repartidas entre varias llamadas. | Parece sencillo para CRUD. | Desaconsejado para transferencias/pagos si no existe una frontera atómica: no satisface RF-03.07 por unir promesas HTTP. |

Escoger A no autoriza desactivar RLS ni usar un `owner_id` proporcionado por el cliente como autoridad. Escoger B no autoriza escribir libremente en tablas desde el navegador. Ambas necesitan una sola ruta de comandos, control de concurrencia y evidencia de exactitud. No se recomienda un API Gateway, microservicios o un ORM adicional antes de demostrar su necesidad.

### 5.3 Dinero y consistencia

PostgreSQL ofrece `numeric`/`decimal` exactos, mientras `real` y `double precision` son aproximados. Elegir precisión/escala y política de redondeo sigue siendo una decisión de producto; la base de datos no la determina por sí sola. [PostgreSQL 17: tipos numéricos](https://www.postgresql.org/docs/17/datatype-numeric.html).

**Recomendación:** evaluar importe como cadena decimal canónica en contratos y representación decimal exacta en el dominio, con `numeric(p,s)` aprobado; alternativa: unidades menores enteras con escala explícita por moneda y tasas representadas exactamente. No elegir silenciosamente dos decimales para todas las divisas. Probar el tipo devuelto por SDK/JSON y la serialización; evitar conversión implícita a `Number`. Recharts puede representar geometría aproximada, pero saldos, agregados y etiquetas monetarias deben proceder de valores exactos; la geometría visual no es cálculo financiero.

Para concurrencia, preferir transacciones cortas y controles adecuados al caso —restricciones únicas, versión o bloqueo— antes que event sourcing, colas o microservicios. No mantener una transacción abierta mientras se llama a Bedrock. Los límites de consultas y diferencias local/nube se deben probar; no asumir equivalencia completa de PostgreSQL administrado con un servidor propio. [AWS: diferencias PostgreSQL](https://docs.aws.amazon.com/amplify/latest/userguide/backend-postgres.html).

### 5.4 IA, archivos y canales

| Tecnología | Capacidad documentada / incertidumbre | Recomendación para velocidad y evidencia |
| --- | --- | --- |
| Bedrock | Soporte regional depende del modelo; acceso puede depender de permisos y activación de proveedor/cuenta. No se ha elegido ni invocado un modelo en `us-east-2`. | Un modelo de texto y uno con imagen, o uno que cubra ambos, con corpus sintético y costos medidos. No asumir que un permiso general de AWS basta. [Regiones](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html), [acceso](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html). |
| Salida estructurada | Bedrock documenta JSON Schema/salida estructurada para modelos compatibles; cumplir un esquema no garantiza importe, fecha o interpretación correctos. | Usar esquema compatible, validación de negocio y confirmación; no un agente con herramientas de escritura autónoma. [Salida estructurada](https://docs.aws.amazon.com/bedrock/latest/userguide/structured-output.html). |
| Privacidad de IA | La configuración del contenido y los servicios usados sigue bajo responsabilidad del equipo. No hay evidencia de política de retención por endpoint/modelo en Vitácora. | Contexto mínimo por petición, sin documentos/voz en logs; resolver almacenamiento, región y revocación antes del contexto completo. [Protección de datos](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html). |
| S3 | La integración da acceso al bucket al servidor, no autorización individual automática para cada objeto. La guía propone verificar acceso al registro del archivo como usuario antes de firmar. | Bucket privado, metadatos de propietario y autorización por objeto; formatos/límites y ciclo de borrado definidos. [Integración y acceso](https://docs.aws.amazon.com/amplify/latest/userguide/integrations-amazon-s3.html). |
| URL prefirmada | Es temporal y puede reutilizarse hasta expirar; no es prueba de consentimiento de un solo uso. Puede reemplazar objeto si la clave ya existe. | Clave de objeto no controlada libremente, TTL corto por aprobar y prueba de reutilización/objeto ajeno; no registrar URLs completas. [S3: URLs prefirmadas](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html). |
| PWA/captura | Next.js documenta manifest/PWA; cámara y micrófono requieren contexto seguro y permiso. Instalación no implica datos financieros offline. | Manifest y experiencia instalable con caché de recursos públicos como base propuesta; carga de archivo como alternativa a cámara. [Next.js PWA](https://nextjs.org/docs/app/guides/progressive-web-apps), [captura](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia). |
| Voz | `SpeechRecognition` tiene disponibilidad limitada y puede enviar audio a un servicio remoto; Transcribe documenta variantes de español, sin probar precisión hondureña. | Evaluar captura breve y transcripción con proveedor compatible; voz de navegador solo donde se haya probado. Comparar costo/privacidad frente a Transcribe; no asumir offline ni fiabilidad universal. [MDN](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition), [Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html). |
| MCP | La especificación HTTP de autorización define OAuth y descubrimiento; stdio sigue otro modelo. Ningún cliente está conectado al producto. | Primero API externa y contrato de confirmación; luego adaptador MCP mínimo si aporta a la demo. No construir un proveedor OAuth casero por conveniencia. [MCP: autorización](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization). |
| Gemini | Honduras figura en disponibilidad de Gemini API/AI Studio. Eso no demuestra que el asistente consumidor permita invocar Vitácora; function calling requiere orquestación del desarrollador. | Resolver qué superficie se quiere integrar. Conservar investigación sin hacerla requisito de entrega ni duplicar Bedrock como proveedor por defecto. [Regiones](https://aistudio.google.com/docs/available-regions), [function calling](https://ai.google.dev/gemini-api/docs/get-started). |
| Alexa | Account linking usa OAuth 2.0 y Amazon recomienda authorization code. Soporte de locale/dispositivo y flujo end-to-end no se han probado aquí. | P1 con límite de investigación y prueba en dispositivo; verificar token, solicitudes y confirmación. No deducir identidad financiera de reconocer una voz. [Requisitos oficiales](https://www.developer.amazon.com/docs/alexaplus/account-linking/requirements-account-linking). |

### 5.5 Interfaz, dependencias y operación

Next.js/TypeScript/Tailwind y shadcn/ui son una combinación razonable para evaluar; shadcn publica una guía específica para Next.js. Motion y Recharts aportan animación y gráficos, pero no son prerrequisitos del contrato financiero. Fijar compatibilidad de React/paquetes con build real y lockfile en una etapa autorizada. Limitar efectos a componentes cliente, cargar gráficos donde hagan falta y usar CSS para transiciones simples. No añadir motor 3D para lograr estética clay ni una segunda biblioteca de UI. [shadcn/Next.js](https://ui.shadcn.com/docs/installation/next), [Motion](https://motion.dev/docs/react), [Recharts](https://recharts.github.io/en-US/guide/installation/).

Vitest, Playwright y GitHub Actions cubren necesidades distintas; no son duplicación automática. Mantener unitarias para reglas y E2E para unos pocos flujos críticos; evitar convertir todas las combinaciones en pruebas E2E lentas. No se verificó su combinación de versiones porque no existe manifiesto ni instalación.

**Límite operativo relevante:** Basic documenta ausencia de recuperación point-in-time y cuotas; se necesita una estrategia de exportación/restauración si se promete recuperación. El backend puede pausarse por inactividad o límites y una petición no garantiza reactivarlo. Monitoreo debe observar disponibilidad y consumo sin mantener cómputo despierto innecesariamente. Definir responsable y recuperación de pausa. No cambiar a un plan de pago sin revisar costo y compatibilidad con las reglas del concurso. [Planes/límites](https://docs.aws.amazon.com/amplify/latest/userguide/pricing.html), [capacidad y pausas](https://docs.aws.amazon.com/amplify/latest/userguide/backend-capacity.html).

Para alertas/recurrencias automáticas, la lógica de servidor de Next.js atiende peticiones; jobs programados pueden necesitar una función y Scheduler externos. No incorporar esa infraestructura hasta definir la semántica aprobada. Polling y cálculo al consultar pueden simplificar lecturas/proyecciones, pero no satisfacen por sí mismos una alerta proactiva fuera de sesión. [AWS: lógica del servidor](https://docs.aws.amazon.com/amplify/latest/userguide/backend-server-logic.html).

## 6. Matriz de las 17 decisiones pendientes

Extraídas sin cambiar IDs de [decisions](decisions/README.md). Todas siguen PENDING. Las fechas son **límites recomendados de planificación**, no compromisos aprobados; si el inicio se retrasa, recalcular el plan sin consumir la reserva final. «Humana: sí» significa aprobar la política/alcance/tecnología relevante; no pedir permiso para cada detalle rutinario posterior.

| ID | Descripción | Alternativas | Recomendación y justificación | Impacto | Momento límite recomendado | Aprobación humana |
| --- | --- | --- | --- | --- | --- | --- |
| DEC-01 | Plataforma, APIs y frontera transaccional. | Gen 3 integrado; otro backend con hosting Amplify; comandos SQL/RPC o módulo Next.js. | Evaluar Gen 3 integrado y una sola ruta de comandos, opción A de 5.2 como punto de partida. Evita operar otra identidad/base y centraliza reglas; comparar con RPC en PoC. | Bloquea dominio, permisos y persistencia. | 19 dic, tras POC-01/02 acotadas y antes del esquema financiero. | Sí: frontera y cualquier sustitución del stack. |
| DEC-02 | Métodos de login, sesiones, recuperación, propagación de identidad y RLS. | Email/password administrado; UI propia sobre SDK; social adicional; proveedor externo. | Un método administrado al inicio y políticas por propietario; diseñar SSR y recuperación verificables. No confundir credenciales de servidor con sesión del usuario. | Bloquea datos privados y API. | Método/identidad antes de POC-02; salida integrada 19 dic. | Sí: método y controles mínimos; detalle de implementación delegable. |
| DEC-03 | Representación, monedas, tasas y redondeo. | Decimales exactos/cadenas; unidades menores con escala; tasas manuales o proveedor. | Decimales exactos de extremo a extremo y tasas explícitas manuales como opción inicial; aprobar monedas y ejemplos sin servicio FX adicional por defecto. | Bloquea todo cálculo y conversión. | Contrato mínimo 19–20 dic, antes de pruebas monetarias y migraciones del dominio. | Sí: monedas, reglas de redondeo/valoración y fuente de tasa. |
| DEC-04 | Instrumentos, transferencias, recurrencias, idempotencia y correcciones. | Registro explícito de hechos/obligaciones; automatismos bancarios; distintas políticas de corrección. | Tabla de eventos financieros y resultados por caso, sin cálculo bancario no especificado; transferencia/pago atómicos, versión e idempotencia. Evitar arquitectura de eventos completa por defecto. | Bloquea movimientos y saldos. | Casos base 20 dic; detalles de cada instrumento antes de su implementación, a más tardar 26 dic. | Sí: semántica financiera; mecanismos técnicos dentro del contrato delegables. |
| DEC-05 | Fórmulas, supuestos y límite base/avanzado. | Flujo de caja explícito; escenarios adicionales; modelos de incertidumbre más amplios. | Un motor determinista compartido por UI/IA, con escenarios transparentes y horizontes acordados. Reduce duplicación y facilita oráculos. | Bloquea proyecciones, no el primer login. | 22 dic; antes del módulo de planificación. | Sí: fórmulas y alcance básico/avanzado. |
| DEC-06 | Consentimiento, revocación, modelo/región e historial IA. | Contexto por petición; historial persistente; uno o varios modelos. | Contexto mínimo por petición, propuesta confirmable y un proveedor inicial. Aprobar retención y revocación incluyendo solicitudes pendientes antes de acceso real al perfil. | Bloquea IA contextual y cambios por canales. | Política antes de POC-03/04; modelo/permisos explorados 19 dic, flujo completo 23 dic. | Sí: datos, proveedor/modelo, retención y uso de otra región. |
| DEC-07 | API externa, Gemini, Alexa y MCP. | REST mínimo; adaptador MCP; skill Alexa; integración Gemini API o asistente consumidor. | REST con permisos/confirmación primero; investigación breve de superficies y autorización, después un adaptador demostrable. No implementar tres servidores de identidad. | Puede bloquear API P0; integraciones específicas son condicionales. | Contrato externo 22 dic; continuar/contingencia 27 dic, sin investigación abierta hasta enero. | Sí: identidad de terceros y selección/contingencia del canal. |
| DEC-08 | Transcripción, facturas, formatos y calidad. | Web Speech probado; captura + Transcribe; modelo visual con revisión; OCR separado. | Evaluar servicios compatibles sin añadir OCR y multimodal a la vez por defecto; corpus sintético y confirmación. Campos esenciales frente a ítems opcionales claros. | Bloquea voz/facturas P0 y costo. | Disponibilidad/región 19 dic; solución y umbrales 23 dic. | Sí: servicio, costo, datos y objetivos; ajuste técnico posterior delegable. |
| DEC-09 | Rachas, rangos, año CEO, descenso, recuperación y personalización. | Reglas declarativas simples; motor configurable complejo; distintas tolerancias de actividad. | Tabla pequeña de reglas aprobadas, tiempo sintético para pruebas y personaje prerenderizado personalizable. Preservar mínimo anual y equidad; no motor genérico. | Bloquea progresión coherente y demo visual. | Conceptos visuales 20 dic; reglas 23 dic, antes de puntuar. | Sí: toda regla que premie/penalice, tiempos y frontera P0/P1. |
| DEC-10 | Puntuación/membresías/privacidad social. | Challenge corto entre amigos; ligas por cohortes; múltiples grupos/temporadas. | Diseñar primero un recorrido social completo, luego ampliar con mismas reglas. Métrica de hábitos sin montos absolutos y revocación por objeto. | P1 competitivo y aislamiento compartido. | 24 dic; decidir profundidad de entrega al revisar capacidad. | Sí: reglas, privacidad y alcance de la versión competitiva. |
| DEC-11 | Tipografía, personaje, componentes y accesibilidad. | Sistema pequeño consistente; biblioteca visual más extensa; 3D runtime o activos clay. | Pocos componentes refinados, tipografía/arte definidos temprano y propuesta de [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/) como objetivo a aprobar, no certificación existente. Evita retrabajo visual. | Afecta todas las pantallas y calidad de ejecución. | Dirección 20 dic; revisión visual continua y final antes de 11 ene. | Sí: identidad y objetivo de accesibilidad; composición rutinaria delegable. |
| DEC-12 | Caché/offline, claves, cierre de sesión y conflictos. | Solo recursos públicos; borradores locales acotados; libro financiero offline sincronizado. | PWA instalable y caché de recursos públicos inicialmente; no cachear finanzas/voz/comprobantes. Si se exige escritura offline, especificar conflictos y borrado aparte. | Evita exposición y una gran fuente de complejidad P0. | Política 19 dic antes de POC-05; no esperar al service worker final. | Sí: profundidad offline y datos en dispositivo. |
| DEC-13 | Archivos, auditoría, eliminación y retención. | Conservar original; extracción temporal; diferentes retenciones y mecanismos de borrado. | Política mínima por tipo de dato, objetos privados con acceso por propietario y auditoría mínima; resolver conservación frente a eliminación explícitamente. | Bloquea datos privados y cargas; no P2 completo. | Mínimo antes de POC-04 y cualquier prueba con perfil; propuesto 23 dic. | Sí: política de datos y privacidad aplicable. |
| DEC-14 | CI/CD, rendimiento, recuperación, disponibilidad y responsables. | CI de calidad sin despliegue; despliegues aprobados; respaldos exportados o recuperación de plan superior. | CI corto, releases aprobadas, objetivos medibles y ensayo de recuperación sintético compatible con el plan; asignar responsable de disponibilidad. | Bloquea entrega estable, no maqueta inicial. | Plan básico 19 dic; objetivos 27 dic; restore/disponibilidad aprobados antes de 11 ene. | Sí: objetivos, responsables y cualquier despliegue/cambio de plan. |
| DEC-15 | Permisos, cuotas, Free Tier y presupuesto. | Basic dentro de límites; menos consumo/captura; plan o servicios alternativos con costo. | Verificar acciones concretas y límites por servicio, aprobar tope de pruebas y operación hasta evaluación. No equiparar consulta STS con permiso de despliegue. | Bloquea toda PoC cloud con recursos/costo. | Antes de cualquier creación/inferencia; objetivo 17 dic y revisión de consumo durante desarrollo. | Sí: gastos, recursos y contingencias de plan/región. |
| DEC-16 | Aceptación detallada, alertas, onboarding y validación. | P0+P1 completo; profundidad mínima P0 y un recorrido P1; recorte temporal explícito. | Aprobar el mínimo competitivo de sección 8 como base de planificación y mantener el objetivo completo. Resolver alertas y criterios; medir utilidad sin resultados inventados. | Bloquea estimación y compromisos de entrega. | Capacidad y alcance 17 dic; criterios de cada incremento antes de implementarlo. | Sí: alcance, prioridades operativas y cualquier cambio a lo aprobado. |
| DEC-17 | Pagos futuros y límite de Cuchumbos. | Cobro de suscripción; registro de aportaciones; eventual transferencia/custodia. | Mantener no custodia/no transferencia y posponer decisión de pagos a P2. No investigar proveedor de pagos ahora. | No bloquea hackathon; evita expansión de riesgo. | Después del hackathon y antes de especificar pagos. | Sí: todo cambio de alcance financiero o comercial. |

No es necesario resolver tipografía final de cada pantalla, todas las reglas P2 o el proveedor de pagos para ejecutar una PoC de plataforma autorizada. Sí deben resolverse su presupuesto, versiones, datos sintéticos, seguridad básica y criterios de salida.

## 7. Matriz de los 11 riesgos existentes

Escala cualitativa: probabilidad Alta/Media/Baja según exposición y evidencia, sin porcentajes; impacto Crítico/Alto/Medio sobre dinero, privacidad o entrega. Urgencia U0 = resolver antes de la actividad indicada; U1 = primera semana; U2 = durante el incremento afectado. No confundir una observación ya presente con una probabilidad futura.

| ID | Riesgo extraído | Probabilidad | Impacto | Urgencia | ¿Bloqueante? | Tratamiento recomendado |
| --- | --- | --- | --- | --- | --- | --- |
| RISK-01 | Compatibilidad Gen 3/Better Auth/PostgreSQL en Windows. | Media: combinación documentada, entorno no probado. | Alto | U0, plataforma | Sí para comprometer arquitectura; no exige resolver AWS MCP. | POC-01/02 acotadas y versiones fijadas; investigar primero restricciones efectivas. |
| RISK-02 | Permisos, cuotas, región, Free Tier y consumo. | Media; permisos futuros desconocidos. | Alto | U0, recursos/inferencia | Sí antes de costo o creación. | Acciones específicas, presupuesto aprobado y costo observado; contingencia explícita. |
| RISK-03 | Conversión, duplicados, tarjetas y conciliación incorrectos. | Alta si se implementa con reglas actuales incompletas. | Crítico | U0, dominio | Sí para escrituras financieras. | Contrato monetario, oráculos y pruebas de concurrencia/rollback. |
| RISK-04 | Aislamiento incompleto entre APIs, IA y archivos. | Alta sin cierre de la frontera de acceso. | Crítico | U0, datos privados | Sí para rutas de datos. | POC-02 ampliada, revisión de acceso privilegiado y objetos; no permitir bypass directo. |
| RISK-05 | Español/facturas/transcripción incorrectos o manipulables. | Alta para errores puntuales; calidad no medida. | Alto | U1, captura | Bloquea afirmar captura fiable; no bloquea registro manual. | Corpus/umbrales, propuesta editable, no invención y confirmación; limitar automatismo. |
| RISK-06 | Gemini/Alexa/MCP no viables o sin confirmación. | Media-Alta; superficie y auth no definidas. | Medio para canales condicionales, Alto si retrasa API P0. | U1, investigación | No bloquea todo el producto; sí prometer cada integración. | REST primero, decidir un cliente y límite de investigación; contingencias con aprobación. |
| RISK-07 | Caché expone finanzas o reconexión duplica. | Media con shell-only; Alta si se agrega escritura offline sin contrato. | Alto | U0 antes de caché sensible | Sí si se almacena/escribe offline; manejable con política mínima. | No guardar datos privados inicialmente; probar logout y reconexión. |
| RISK-08 | Puntuación injusta o exposición en competencia. | Media-Alta por reglas no definidas. | Alto | U1 para reglas, U2 para UI | Bloquea puntuar/compartir, no plataforma. | Casos de equidad, emergencias, ausencia y membresía; reglas únicas de hábito. |
| RISK-09 | Alcance/plazo frente a estabilidad. | Alta; sin capacidad ni estimaciones previas. | Alto | U0, planificación | Sí para aprobar compromiso completo. | Mínimo competitivo, hitos con salida, reserva final y revisión semanal. |
| RISK-10 | Windows bloquea AWS MCP de desarrollo. | Manifestado históricamente; persistencia actual no revalidada. | Medio | U2 salvo dependencia real | No es bloqueo general de CLI/producto. | Usar vía CLI permitida tras su validación; resolución administrativa sin eludir políticas. |
| RISK-11 | URL, costos o materiales insuficientes durante evaluación. | Media-Alta sin operación definida. | Alto: puede impedir evaluación. | U1 planificación; U0 antes de entregar | Sí para enviar una entrega lista. | Demo sintética, monitor/recuperación, cuotas, costos reales, video/artículo y revisión de enlaces. |

**Riesgos nuevos observados, sin añadirlos al registro canónico:** exposición de metadatos locales antes de publicar (AUD-H01, situación presente, impacto Alto, U0 antes del primer commit) y recuperación/pausa no cubierta por el plan operativo (AUD-H06, probabilidad Media, impacto Alto, U1). Deben asignarse al responsable humano junto con RISK-02/11, sin crear infraestructura de monitoreo compleja por defecto.

## 8. Viabilidad del hackathon

### 8.1 Ventana, capacidad y estimación

La fuente oficial mantiene el cierre el **15 de enero de 2027 a las 11:59 PM PT** y una evaluación posterior que exige continuidad del acceso. Se corroboraron las reglas mediante la página oficial y su contenido indexado; la lectura directa vuelve a presentar la pestaña general. No tratar el 15 de enero como fecha de apagar servicios. [Reglas del concurso](https://builder.aws.com/build/hackathons/f6996585-e410-3e91-911c-cffaf779e7ae/amplify-your-ideas?tab=rules).

**Estimación del auditor, no compromiso:** rangos en jornadas equivalentes de seis horas de trabajo concentrado, incluyendo revisión humana y sin atribuir multiplicadores de productividad a agentes. La unidad sirve para comparar esfuerzo; no presupone que el equipo disponga de esas horas cada día. Se superponen algunas tareas; no sumar filas como duración de calendario de un equipo desconocido. No incluyen reescritura grande de plataforma o bloqueos de permisos prolongados.

| Paquete | Esfuerzo orientativo |
| --- | --- |
| Plataforma, identidad y aislamiento | 2–4 jornadas |
| Contrato financiero y gestión individual | 5–8 jornadas |
| Proyecciones y asistencia contextual | 3–5 jornadas |
| Voz, factura, PWA y API externa mínima | 3–5 jornadas |
| Progresión, personaje y personalización básica | 2–3 jornadas |
| Experiencia social P1 y extras de su alcance | 3–5 jornadas |
| Diseño visual/accesibilidad transversal | 2–3 jornadas |
| Integración, seguridad, exactitud y recuperación | 3–4 jornadas |
| Despliegue de entrega, video, artículo y revisión | 2–3 jornadas |
| **Total de referencia, antes de contingencias importantes** | **25–40 jornadas equivalentes** |

No hay base para asegurar que esa capacidad existe. Si la dedicación humana efectiva es parcial, las horas no aumentan porque haya dos agentes. La coordinación, decisiones y validación siguen consumiendo capacidad. **P0 profundo más todo P1 es de alto riesgo; el mínimo competitivo puede ser viable condicionado a plataforma/autorización tempranas, reglas acotadas y dedicación suficiente.** No se declara imposible ni garantizado.

### 8.2 Camino crítico y orden

Permisos/presupuesto y alcance → plataforma pública mínima → identidad/aislamiento → contrato monetario y transacción validada → registro y correcciones → saldos/conciliación/instrumentos → proyecciones y propuestas IA confirmadas → captura multimodal y API externa → progresión → recorrido social → endurecimiento y materiales.

Diseño, accesibilidad y narrativa empiezan con los flujos iniciales y se revisan en cada incremento. Investigar cámara/micrófono, acceso Bedrock y viabilidad del emisor de autorización externo pronto evita descubrir una limitación de P0 al final. No esperar a terminar todas las pantallas para desplegar una preview ni a P1 para probar acceso cruzado.

### 8.3 Calendario propuesto, sujeto a aprobación

| Ventana | Trabajo y salida propuesta |
| --- | --- |
| 17–19 dic | Resolver presupuesto/capacidad, ajustar PoC, plataforma/autenticación y puerta financiera mínima; explorar permisos de IA y voz. Elegir dirección visual en paralelo al trabajo de plataforma. |
| 20–26 dic | Núcleo individual: cuentas, importes, movimientos, transferencias/pagos, correcciones, presupuestos/metas, conciliación y recurrencias con semántica aprobada. UI de registro refinada desde este bloque. |
| 27 dic–2 ene | Proyecciones, IA contextual y captura texto/voz/factura, PWA y contrato de integración. Revisar costos y calidad con evidencia. Consolidar progresión. |
| 3–7 ene | Recorrido social mínimo y refinamiento de P1 según evidencia de P0; integración end-to-end. Objetivo: versión candidata completa el 7 ene. No iniciar una integración incierta al terminar este bloque. |
| 8–11 ene | **Reserva de cuatro días:** regresión financiera, permisos, archivos, concurrencia, accesibilidad, móvil, recuperación y disponibilidad; correcciones visuales. Congelar funciones nuevas. |
| 12–13 ene | **Reserva de dos días:** video, artículo, costos reales, README ejecutable ya verificado, evidencia de Toolkit y revisión de narrativa. Guion y notas deben haberse preparado durante desarrollo. |
| 14–15 ene | **Reserva de dos días:** simulacro de entrega, enlaces y acceso de jueces, publicación autorizada y contingencias. No dejar primer despliegue para esta ventana. |
| Después del cierre | Mantener acceso y consumo bajo control durante evaluación, con responsable designado y atención a comunicaciones oficiales. |

Las fiestas y otras obligaciones no se conocen; confirmar disponibilidad antes de adoptar estas fechas. Si las primeras puertas no salen a tiempo, pedir decisión de alcance o contingencia, no consumir automáticamente los ocho días de reserva final.

### 8.4 Mínimo competitivo propuesto

Esta es una **propuesta de profundidad de entrega**, no una sustitución del catálogo ni una autorización para omitir P0. Mantiene las familias P0 y añade una muestra social P1; cualquier limitación no compatible con el requisito aprobado requiere DEC-16 explícita.

- Registro/sesión administrados, perfil y onboarding progresivo guiado con omisión/continuación.
- Cuentas propias y gestión de ingresos/gastos, transferencias, tarjetas/préstamos con profundidad expresamente acordada, recurrencias, presupuestos, metas, conciliación y correcciones trazables. Ningún cálculo bancario automático sin contrato.
- Multidivisa real en un conjunto inicial aprobado —por ejemplo HNL y USD como propuesta, no selección vigente— con importes originales, tasas explícitas y cálculos exactos; no sumar monedas sin conversión.
- Proyecciones en los horizontes aprobados usando un motor sencillo y explicable; consulta IA contextual, extracción en texto y confirmación de cambios.
- Voz y factura con extracción de campos esenciales y corrección humana; ítems cuando resulten legibles. PWA instalable, acceso móvil y política offline mínima aprobada.
- API externa autenticada con propuesta/confirmación y un consumidor de prueba controlado; no exigir Gemini, Alexa o MCP como prueba de esta API P0.
- Rachas/rangos/niveles y personaje clay original personalizable; historia y accesorios conservados conforme a reglas aprobadas. No es necesario render 3D en tiempo real.
- Un recorrido social completo P1 —por ejemplo amistad y challenge privado de hábitos—, probado de extremo a extremo. El resto del P1 se conserva como objetivo completo; limitarlo en la entrega necesita aprobación humana.
- Evidencia financiera/seguridad, diseño cuidado y cuatro criterios de evaluación equilibrados; no depender de cantidad de funciones como argumento competitivo.

**Objetivo completo:** todas las familias P0 con detalle aceptado y todo P1: simulaciones avanzadas, educación, atuendos/moneda, ligas, amigos, challenges y metas grupales; Alexa únicamente si su condición de viabilidad se satisface. Gemini/MCP mantienen su naturaleza de investigación/mecanismo posible. No incluyen P2 ni monetización anticipada.

### 8.5 Contingencias propuestas

| Disparador | Contingencia que conserva garantías | Decisión necesaria |
| --- | --- | --- |
| Gen 3 falla en Windows pero CLI/despliegue son viables. | Diagnosticar runtime permitido o evaluar desarrollo contra preview aislada, con costos aprobados. No construir otra plataforma por reflejo ni eludir Windows. | DEC-01/15; autorización específica de recursos. |
| Gen 3 no cumple requisito esencial. | Evaluar hosting Amplify con backend alternativo más conocido; cuantificar costo/plazo y revalidar identidad/aislamiento y cumplimiento del concurso. No cambio automático a Gen 2/Cognito u otra base. | Aprobación humana del stack y de impacto en hackathon. |
| Modelo/proveedor sin acceso o calidad insuficiente. | Probar otro modelo disponible y limitar contexto/automatismo; mantener captura editable y no anunciar IA inexistente. Un formulario manual de respaldo no satisface por sí solo RF-05. | DEC-06/08/15; si se omite capacidad P0, DEC-16. |
| Voz de navegador no compatible. | Captura breve y transcripción de servidor aprobada; texto como fallback visible. Texto no sustituye silenciosamente voz P0. | DEC-08 y presupuesto. |
| Factura con productos poco legibles. | Extraer campos esenciales y solicitar revisión de ítems; no crear gastos por ítem además del total ni inventar productos. | Aprobar corpus/criterios; no altera el «cuando sea posible». |
| Alexa/Gemini/MCP no viables. | Conservar REST P0 y demostración controlada de consumidor autorizado; registrar límite real de los canales. | DEC-07 para contingencia; no declararlos integrados. |
| P1 o simulaciones exceden capacidad. | Entregar un recorrido social robusto y mantener objetivo completo documentado, con decisión explícita sobre profundidad/entrega pendiente. | DEC-10/16; no mover funcionalidades unilateralmente a P2. |
| Se aproxima cuota/pausa del plan. | Reducir consumo no esencial, corregir cargas/monitoreo, restaurar/reanudar conforme al plan; revisar elegibilidad antes de considerar pago. | DEC-14/15 y revisión humana de reglas oficiales. |

El criterio de salida comercial no es rentabilidad. Se recomienda mostrar un flujo convincente: revisar situación → registrar por un canal de baja fricción → confirmar → ver impacto exacto en meta/proyección → reconocer hábito → compartir progreso autorizado. No atribuir mejoras de finanzas o retención sin observación real.

## 9. Auditoría del repositorio y publicación

### 9.1 Observaciones verificadas

| Elemento | Resultado LOCAL | Tratamiento recomendado antes de publicar |
| --- | --- | --- |
| Git | `main`, sin HEAD/commits ni archivos rastreados. Todos los archivos actuales están sin seguimiento. | No confundir presencia local con contenido del remoto. Selección explícita de archivos y revisión de staged diff en una etapa autorizada. |
| Remoto | `origin` configurado hacia GitHub; sin credenciales incrustadas en la URL observada. | No se consultó visibilidad remota ni se verificó contenido publicado; comprobar posteriormente sin cambiarla por esta auditoría. |
| `.gitignore` | Ausente; `.git/info/exclude` solo contiene comentarios de plantilla. | Crear y revisar en una tarea posterior autorizada; esta auditoría solo crea el informe. |
| `.codex-diagnostics/validation-results.json` | Un identificador de cuenta AWS y metadatos de identidad/entorno; sin reproducir sus valores. | Mantener privado y excluido; no es archivo de producto. La presencia de identificador no justifica afirmar robo de credenciales. |
| Otros JSON de diagnóstico | Rutas personales, eventos de seguridad, política local y huellas de configuración. | Excluir evidencia bruta; conservar fuera de la selección pública. |
| Scripts de diagnóstico | Rutas específicas; un script modifica configuración global, el otro captura identidad en resultados. | No publicarlos como herramientas de producto ni ejecutarlos como preparación del commit. |
| `INFORME-AWS-MCP.md` | Información de equipo/rutas/configuración; no se observó una credencial secreta literal. | Preparar una versión pública saneada y guardar original privado. Excluirlo sin ajustar referencias dejaría enlaces rotos: revisar ambas cosas en tarea posterior. |
| LICENSE | Texto completo presente, AGPL-3.0-only declarada en README; huella conservada. | Incluir sin modificar. Revisar licencias/atribuciones de futuras dependencias y activos cuando existan. |
| README | Estado inicial honesto; aún no hay instalación comprobable porque no existe app. | Antes de entregar al concurso deberá describir cómo ejecutar la implementación real, sin comandos inventados. |

La inspección de los 35 archivos buscó patrones de claves AWS, credenciales literales habituales, claves privadas, JWT, tokens GitHub, claves Google y URLs con contraseña. Solo produjo la coincidencia identificativa señalada, corroborada por lectura. **No prueba ausencia exhaustiva de secretos**: formatos no reconocidos, contenido remoto, historia inexistente localmente o archivos fuera de este repositorio no quedaron certificados.

### 9.2 Contenido propuesto para futuras exclusiones

Sin crear `.gitignore` ahora, se recomienda revisar exclusiones para `.codex-diagnostics/`, `.env` y variantes con secretos —con excepción explícita de ejemplos saneados—, `.secrets/`, archivos de estado local de Amplify, dumps/respaldos, tokens/cookies de prueba, fixtures reales, logs, dependencias instaladas y salidas de compilación/pruebas. Distinguir configuración versionable de estado privado; **no excluir en bloque `amplify.jsonc`, migraciones o lockfile**. Confirmar las rutas generadas reales antes de fijar patrones.

### 9.3 Puerta del primer commit y del repositorio público

Propuesta para una tarea posterior: aprobar saneamiento/exclusiones → inspeccionar la selección exacta → repetir revisión sensible sobre esos archivos → verificar licencia/enlaces → revisar staged diff → ejecutar commit solo con autorización. Nunca usar el resultado de un escaneo básico como aprobación automática de todos los diagnósticos.

El requisito público del hackathon todavía no está demostrado: faltan código de aplicación, un primer historial local y verificación de acceso al remoto. La licencia/README satisfacen sus partes documentales, no todo HACK-04. La aprobación OSI de AGPL no garantiza compatibilidad de todos los activos futuros ni sustituye la revisión de originalidad de la entrega. No se cambió visibilidad ni se pidió acceder a credenciales.

## 10. Auditoría de las siete PoC y orden recomendado

### 10.1 Evaluación de suficiencia

Todos los planes separan resultado esperado de observado, emplean datos sintéticos y exigen autorización para recursos/costos. Se conservan esas fortalezas. **Ninguno satisface hoy una puerta de ejecución cerrada**: faltan responsables, parámetros y presupuesto; completarlos por PoC evita burocracia sobre experimentos que quizá no se ejecuten.

| Plan original | Suficiencia actual | Ampliación propuesta antes de ejecutar | Salida verificable mínima |
| --- | --- | --- | --- |
| [POC-01](specs/POC-01-amplify.md) | Parcial; «demostrar integración» y registrar costos no fijan combinación o fallo aceptable. | Versiones/adaptador/runtime, prueba local y nube, reinicio, migración fallida, límites de plan, ausencia de secretos cliente y uso real de Toolkit. Separar explorar de aceptar. | Build y URL reales de preview, persistencia tras reinicio, evidencia de permisos/límites/costo, sin dar por terminada identidad. |
| [POC-02](specs/POC-02-auth-isolation.md) | Parcial; falta ruta administrativa, dueño falsificado y sesión SSR/caché. | Matriz A/B/anónimo, sesiones vencidas, dueño/relaciones manipulados, grants/views/RPC, Data API directa y SQL de servidor. Probar denegación como ausencia de fuga/cambio, no un código HTTP único. | Ninguna lectura o mutación cruzada por cada ruta; demostrar también que el acceso propio sí funciona, local y nube. |
| [POC-03](specs/POC-03-spanish-expenses.md) | Parcial; no corpus ni umbrales, no contenido confirmable inmutable. | Modelo/región/versión, ejemplos anotados con acentos/monedas/fechas, adversarios, revocación, confirmación alterada/repetida, costo/latencia. Acordar tolerancia antes de evaluar. | Resultados por caso, errores visibles y cero persistencias no autorizadas en el conjunto probado; no prometer exactitud general por conformidad JSON. |
| [POC-04](specs/POC-04-honduran-receipts.md) | Parcial; sin tamaño/formato, dataset o condiciones de pérdida de datos. | Facturas sintéticas con totales/ítems/impuestos/descuentos, baja legibilidad, mismo archivo repetido y dos compras legítimas iguales; accesos S3, URL reutilizada, archivo inválido, borrado y prompt injection. | Extracción evaluada por campo, corrección/confirmación y acceso privado probados; distinguir fracaso legible de dato inventado. |
| [POC-05](specs/POC-05-pwa.md) | Parcial; sin matriz de dispositivos o captura/transcripción aceptadas. | Al menos las combinaciones móviles y escritorio acordadas; permiso ignorado/denegado/revocado, formato de audio, cambio de usuario y logout, caché, actualización del service worker y reconexión. | Instalación/captura en combinaciones realmente probadas y política local cumplida; documentar dónde no funciona. |
| [POC-06](specs/POC-06-alexa.md) | Parcial y condicional; no contrato OAuth ni dispositivo/locale fijados. | Account linking, expiración/revocación, validación de solicitudes, reenvío, usuario de hogar incorrecto, confirmación de contenido y duplicados. Definir límite de investigación. | Una operación sintética de principio a fin en dispositivo acordado o informe de inviabilidad; reconocimiento de voz aislado no cuenta. |
| [POC-07](specs/POC-07-mcp-assistants.md) | Parcial; «seleccionar transporte/auth» aún es hipótesis. | Versión/cliente, autorización compatible, scopes y audiencia, identidad por herramienta, entradas adversarias y confirmación independiente del texto del modelo. Comparar complejidad con REST. | Consulta propia y comando confirmado con errores/revocación/cross-user probados, o no adopción motivada. |

### 10.2 Puerta financiera propuesta, sin crear una octava PoC

Ampliar el trabajo futuro de POC-01/02 con una validación financiera acotada, una vez aprobados los ejemplos de DEC-03/04. No es ejecución ni modificación de esos planes en esta auditoría. Criterios propuestos:

- **VF-01:** ida y vuelta de valores exactos entre entrada, contrato, SDK/SQL y salida, incluidos redondeo y límites definidos; comparar contra resultados aprobados independientemente.
- **VF-02:** transferencia entre cuentas propias con todos sus efectos en una transacción; fallo intermedio no deja cambios parciales. Para distintas monedas, verificar las reglas aprobadas sin sumar importes heterogéneos.
- **VF-03:** compra y pago de tarjeta sin doble gasto; devolución, interés o comisión se clasifican conforme a ejemplos aprobados.
- **VF-04:** reintentos simultáneos con la misma clave registran una sola operación; misma clave con distinto contenido no se acepta silenciosamente; dos compras legítimas iguales siguen siendo posibles.
- **VF-05:** edición concurrente, fallo de conexión después de commit y reintento producen un estado trazable; confirmar una propuesta obsoleta no ejecuta un cambio distinto al mostrado.
- **VF-06:** conciliación y corrección conservan consistencia y trazabilidad; simulaciones/recurrencias previstas nunca se contabilizan por la sola consulta.

No deben quedar valores esperados elegidos por el propio código a probar ni por Bedrock. La puerta financiera bloquea escrituras reales del producto, no la exploración sintética de renderizado o disponibilidad del modelo.

### 10.3 Orden recomendado

| Orden | Plan | Motivo y dependencia |
| --- | --- | --- |
| 1 | POC-01, plataforma mínima | Elimina riesgo de entorno/adaptador, permisos y URL. No esperar a desarrollar UI completa. |
| 2 | POC-02 y puerta financiera VF | Probar sesión/aislamiento y viabilidad de comando atómico antes de construir saldos o canales. Decisiones monetarias mínimas previas. |
| 3 | POC-05, permisos/captura/PWA mínima | Descubrir temprano incompatibilidad de cámara/micrófono y política offline. Una parte puede explorarse mientras se especifica el dominio, con app sintética. |
| 4 | POC-03, español por texto | Disponibilidad inicial de modelo/permisos puede investigarse antes; aceptación integrada requiere consentimiento y confirmación. |
| 5 | POC-04, facturas | Reutiliza propuesta/confirmación y aislamiento; añade archivos privados y extracción visual. |
| 6 | POC-07, MCP si aporta | API REST y autorización ya demostradas; no convertir MCP en requisito previo de finanzas. |
| 7 | POC-06, Alexa condicional | Mayor dependencia de identidad externa, dispositivo y disponibilidad. Un análisis documental corto de inviabilidad puede preceder sin implementar. |

Gemini requiere investigación de superficie/región temprana y breve, no una octava integración obligatoria. Ningún resultado de esta sección debe marcarse «satisfactorio» hasta una ejecución futura autorizada y evidenciada.

## 11. Preguntas que requieren aprobación humana

Estas preguntas son la salida de la auditoría; **no se ejecuta trabajo dependiente ni se asume aprobación por silencio**.

1. ¿Qué dedicación humana efectiva y presupuesto de PoC/operación estarán disponibles hasta la entrega y durante evaluación? ¿Quién responderá a incidencias?
2. ¿Se aprueba el mínimo competitivo de 8.4 como profundidad inicial de entrega, manteniendo íntegro el catálogo y el objetivo completo P0/P1? ¿Qué frontera tendrá cada instrumento financiero y cada simulación?
3. ¿Se autoriza evaluar la opción A de frontera de comandos frente a RPC, exigiendo pruebas explícitas de acceso privilegiado y transacciones antes de adoptarla?
4. ¿Qué monedas, reglas de redondeo, tasas, fechas y tratamiento de tarjetas/préstamos/conciliación se aprueban como contrato mínimo? ¿Quién valida los resultados financieros esperados?
5. ¿Se aprueba PWA instalable sin almacenamiento privado offline como primera profundidad, y qué dispositivos/navegadores deben soportarse realmente para voz/cámara?
6. ¿Qué modelo/región, contexto, retención y revocación de IA se permiten, y qué presupuesto se acepta para transcripción/facturas?
7. ¿«Gemini» significa API propia o integración con el asistente consumidor? ¿Qué canal externo se prioriza y qué límite se pone a investigación Alexa/MCP?
8. ¿Qué actividad significativa, protección ante emergencias, descenso/recuperación, cómputo anual y visibilidad social se aprueban sin premiar riqueza o número de transacciones?
9. ¿Se aprueba una tarea posterior de `.gitignore` y saneamiento del informe AWS MCP, preservando evidencia privada y corrigiendo referencias públicas, antes del primer commit?
10. ¿Se aprueban los criterios ampliados y responsables de POC-01/02 con puerta financiera, los objetivos visuales/accesibilidad y la reserva final de pruebas/materiales?

No se exige aprobar pagos P2, monetización o un sistema social completo para autorizar una PoC de plataforma limitada. Tampoco se considera que el mandato de auditar autorice recursos, instalaciones o despliegues.

## 12. Condiciones para reconsiderar el veredicto

Para pasar a **aprobado con condiciones** para ejecutar las primeras PoC, se recomienda contar con:

- Decisión humana sobre capacidad, profundidad de entrega y presupuesto, sin retirar requisitos por iniciativa del agente.
- Frontera de autorización/operación y contrato monetario mínimo suficientemente concretos para validar POC-01/02; resultados esperados sintéticos acordados.
- Planes de las primeras PoC con versiones, responsables, parámetros, costo máximo, datos sintéticos y criterios de aceptación completos, incluyendo VF y pruebas privilegiadas.
- Política mínima de datos/consentimiento/offline correspondiente a cada experimento; prohibición de datos financieros reales en sus pruebas.
- Antes de publicar, saneamiento y exclusiones del repositorio verificados; antes de enviar, acceso público, continuidad, costos y materiales comprobados.

La ejecución satisfactoria posterior será necesaria para afirmar arquitectura validada. Esta auditoría no condiciona todo avance a resolver las 17 decisiones en profundidad ni solicita sobreingeniería de controles: exige cerrar cada bloqueo antes de la operación que protege.

## 13. Verificaciones de cierre y alcance de cambios

Único archivo creado por SDD-02: `docs/SDD02_AUDIT.md`. Se compararon por SHA-256 los 35 archivos preexistentes y permanecen íntegros; no se modificaron ni añadieron al índice. LICENSE conserva la huella previamente registrada, sin alterar su texto. Se verificaron 28 enlaces locales válidos del informe, cobertura individual de los 73 IDs sin omisiones ni duplicados, 17 filas de decisiones y 11 de riesgos, y formato con Git incluyendo el archivo no rastreado mediante `diff --no-index --check`, sin incidencias. Esta verificación es documental, no ejecución de una PoC.

El repositorio sigue en `main`, sin commits ni archivos rastreados. El estado compacto conserva los archivos/carpetas previos sin seguimiento y muestra `docs/` con el informe nuevo; no equivale a una modificación de los documentos auditados. No se creó `.gitignore`, ni archivos temporales de auditoría en el repositorio.

No se implementaron funcionalidades, instalaron dependencias, ejecutaron PoC, crearon recursos AWS, realizaron commits/push/merge/despliegues ni cambió visibilidad. **Trabajo detenido al entregar este informe; no se avanza automáticamente a otra etapa.**
