# Requisitos y prioridades

Fuentes: solicitudes humanas SDD-01 y SDD-02B, 2026-12-16. Este catálogo es la fuente de verdad del alcance. **Ninguna capacidad está implementada.** Se conservan los 73 IDs iniciales y se añaden detalles con IDs nuevos, sin renumeración. Estados según [convenciones](README.md); no certifican funcionamiento. El [registro DEC](decisions/README.md) separa producto aprobado, propuesta técnica, aprobación humana pendiente y PoC pendiente.

## Matriz de alcance

| ID | Dominio | Prioridad | Estado de decisión | Dependencia o límite principal |
| --- | --- | --- | --- | --- |
| RF-01 | Identidad y onboarding | P0 | CONFIRMED | POC-02; consentimiento e identidad aislada. |
| RF-02 | Gestión financiera y multidivisa | P0 | CONFIRMED | RF-03 y decisiones monetarias. |
| RF-03 | Precisión e integridad | P0 | CONFIRMED | Condición transversal; reglas detalladas pendientes. |
| RF-04 | Proyecciones | P0; simulación avanzada P1 | CONFIRMED | Motor determinista y supuestos visibles. |
| RF-05 | IA contextual | P0; educación y simulación avanzada P1 | CONFIRMED | Consentimiento, RF-03, POC-03/04. |
| RF-06 | Registro e integraciones | P0; Alexa P1 condicional | CONFIRMED / PROVISIONAL | Gemini investigación; MCP posible, sin integración probada. |
| RF-07 | Gamificación | P0 básico; atuendos y moneda P1 | CONFIRMED / PROVISIONAL | Jerarquía provisional y criterios pendientes. |
| RF-08 | Comunidad | P1 | CONFIRMED | RF-01, RF-07, aislamiento y privacidad. |
| RF-09 | Cuchumbos | P2 | DEFERRED | Sin custodia ni transferencias. |
| RF-10 | Capacidades futuras | P2 | DEFERRED | Sin monetización antes de finalizar el hackathon. |
| RF-11 | Acompañamiento financiero progresivo | P0 transversal | CONFIRMED; tiempos PROVISIONAL | Onboarding, dashboard y misiones declarativas; separado del rango profesional. |
| RNF-01 | Responsive, PWA y accesibilidad | P0 | CONFIRMED | Online para operaciones financieras; offline informativo; objetivo WCAG 2.2 AA. |
| RNF-02 | Seguridad y privacidad | Transversal P0/P1/P2 | CONFIRMED | [SECURITY](SECURITY.md). |
| RNF-03 | Calidad, operación y recuperación | Transversal P0/P1/P2 | CONFIRMED | [TESTING](TESTING.md), [OPERATIONS](OPERATIONS.md). |
| RNF-04 | Presupuesto y autorizaciones | Transversal | CONFIRMED; alertas PROVISIONAL | Objetivo USD 0, máximo USD 10; sin autorización implícita para recursos/inferencia. |

P0 es el núcleo imprescindible; P1, los diferenciadores del hackathon; P2, el trabajo posterior. Una dependencia no demostrada no se considera resuelta por aparecer en P0. Los conflictos se elevan al responsable humano sin recortar alcance unilateralmente.

## RF-01 — Identidad y onboarding

Estado **CONFIRMED**, P0.

| ID | Requisito |
| --- | --- |
| RF-01.01 | Registro, inicio de sesión y perfil individual. |
| RF-01.02 | Selección de moneda principal e identificación de objetivos financieros. |
| RF-01.03 | Recoger ingresos, ahorros, deudas, obligaciones y gastos recurrentes y variables. |
| RF-01.04 | Evaluación opcional del conocimiento financiero. |
| RF-01.05 | Onboarding progresivo, amigable y conversacional, sin sobrecarga. |
| RF-01.06 | Omitir preguntas, guardar progreso y continuar posteriormente. |

SDD-02B refina RF-01.02/03/05/06 mediante RF-11: configuración adaptativa, presentación progresiva y elección de continuar o terminar al cerrar una etapa. No crear movimientos contables al guardar una respuesta de onboarding sin el flujo de alta correspondiente.

Campos obligatorios, métodos de acceso y recuperación de cuenta: **PENDING**, DEC-02/16. Omitir preguntas no debe interpretarse como permiso para omitir controles de autenticación.

## RF-02 — Gestión financiera

Estado **CONFIRMED**, P0.

| ID | Requisito |
| --- | --- |
| RF-02.01 | Gestionar cuentas bancarias, efectivo y ahorros. No implica conexión bancaria automática. |
| RF-02.02 | Registrar ingresos y gastos con categorías. |
| RF-02.03 | Gestionar tarjetas, cuotas, fechas de corte/pago, saldos pendientes y movimientos flotantes, sin fórmulas bancarias inventadas. |
| RF-02.04 | Gestionar préstamos y cuotas, distinguiendo principal, intereses y comisiones. |
| RF-02.05 | Registrar transferencias entre cuentas. |
| RF-02.06 | Gestionar movimientos recurrentes, configurables individualmente como registro automático o confirmación manual; separar previstos y contabilizados. |
| RF-02.07 | Gestionar presupuestos y metas de ahorro. |
| RF-02.08 | Conciliar saldos manualmente. |
| RF-02.09 | Conservar historial y permitir correcciones de movimientos. |
| RF-02.10 | Soportar múltiples divisas, inicialmente HNL y USD, con moneda principal configurable y arquitectura extensible. |

Se diferencian ingresos, gastos, transferencias, compras/pagos de tarjeta, préstamos, ahorros, reembolsos y ajustes. Los movimientos flotantes y las obligaciones no deben confundirse con hechos contabilizados. El [contrato preliminar](DATA_MODEL.md) separa reglas aprobadas, ejemplos sintéticos y propuestas aún pendientes sobre saldos/disponibilidad, tasas y fechas. No hay esquema físico ni fórmulas bancarias aprobadas.

## RF-03 — Precisión financiera

Estado **CONFIRMED**, P0 y transversal a cualquier operación monetaria.

| ID | Invariante requerido |
| --- | --- |
| RF-03.01 | Usar aritmética decimal exacta; no usar punto flotante ni JavaScript Number para cálculos monetarios. PostgreSQL NUMERIC y cadenas decimales en API son la propuesta técnica preferida, pendiente de PoC. |
| RF-03.02 | Conservar moneda, importe original y tasa histórica aplicada; tipo de cambio híbrido automático cuando haya fuente confiable, con modificación manual. La fuente automática no bloquea el MVP. |
| RF-03.03 | Separar movimientos reales de proyecciones. |
| RF-03.04 | Evitar registros duplicados. |
| RF-03.05 | No contabilizar transferencias internas como gastos. |
| RF-03.06 | Evitar duplicar gastos al pagar tarjetas de crédito. |
| RF-03.07 | Garantizar atomicidad, integridad, idempotencia y control de concurrencia. |
| RF-03.08 | Mantener trazabilidad de modificaciones. |
| RF-03.09 | Cálculos deterministas; la IA no será la fuente de verdad de los saldos. |

La política está aprobada en DEC-03/04; escalas, redondeo, valoración, fuente automática, plazos y mecanismos siguen como propuestas o pendientes en [DATA_MODEL](DATA_MODEL.md). VF-01 a VF-06 tienen oráculos documentales sintéticos en [TESTING](TESTING.md); no son resultados experimentales.

## RF-04 — Proyecciones financieras

Estado **CONFIRMED**.

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-04.01 | Proyecciones semanales, quincenales, mensuales y anuales. | P0 |
| RF-04.02 | Identificar obligaciones futuras y capacidad estimada de gasto diario. | P0 |
| RF-04.03 | Simular compras e imprevistos y evaluar impacto sobre metas. | P0 base; P1 avanzado |
| RF-04.04 | Proyectar ahorro y reducción de deuda. | P0 |
| RF-04.05 | Identificar claramente estimaciones y supuestos. | P0 |
| RF-04.06 | Permitir horizontes de proyección personalizados. | P0, CONFIRMED SDD-02B |
| RF-04.07 | Configurar calendarios de ingresos y obligaciones; estimar capacidad considerando liquidez, obligaciones y metas con un motor determinista compartido. | P0, CONFIRMED SDD-02B |
| RF-04.08 | Distinguir ingresos recibidos, previstos e inciertos y excluir los inciertos de la capacidad recomendada. | PROVISIONAL; aprobación definitiva humana pendiente |

Las alertas preventivas están aprobadas funcionalmente y se vinculan a RF-05.06; su prioridad de entrega y canales siguen PENDING. Fórmulas, quincenas, déficit temporal y frontera base/avanzado: propuestas o PENDING en DEC-04/05/16. No presentar RF-04.08 como política aprobada. Una simulación no crea movimientos reales.

## RF-05 — Inteligencia artificial

Estado **CONFIRMED** para capacidades y límites; proveedor/modelo y operación **PROVISIONAL** según arquitectura.

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-05.01 | Consultar información financiera e interpretar ingresos y gastos en lenguaje natural. | P0 |
| RF-05.02 | Clasificar movimientos e interpretar facturas. | P0 |
| RF-05.03 | Explicar conceptos y proporcionar educación financiera contextual. | P1 |
| RF-05.04 | Simular utilizando cálculos deterministas. | P0 base; P1 avanzado |
| RF-05.05 | Generar recomendaciones contextualizadas e identificar riesgos financieros. | P0 |
| RF-05.06 | Emitir alertas proactivas configurables. | PENDING: ubicar en P0/P1, DEC-16 |
| RF-05.07 | Acceso autorizado al perfil financiero propio con consentimiento revocable, minimizando el contexto de cada solicitud. | P0 |
| RF-05.08 | No consultar datos privados de otros usuarios; confirmar explícitamente cada modificación mediante IA con propuesta específica, inmutable, versionada y de uso único. | P0, transversal |
| RF-05.09 | Memoria selectiva, estructurada, editable y eliminable; sin infraestructura vectorial innecesaria. | P0, CONFIRMED SDD-02B; parámetros pendientes |
| RF-05.10 | Asistencia reactiva y proactiva, explicaciones adaptadas al conocimiento y recomendación del siguiente paso de acompañamiento; la IA no controla permisos, cálculos ni reglas de progresión. | P0 acompañamiento/reactiva; canales de proactividad pendientes |

Bedrock es proveedor candidato, pendiente de PoC, región y presupuesto. Memoria editable no equivale a almacenar todas las conversaciones. RF-05.03 conserva educación contextual P1; adaptar una explicación del asistente al nivel del usuario no obliga a abrir ese módulo. El contrato de consentimiento/propuesta y los parámetros pendientes se mantienen en [SECURITY](SECURITY.md). No se ha asignado silenciosamente a P0 todo canal de notificación externa.

## RF-06 — Registro con mínima fricción

| ID | Requisito o investigación | Prioridad | Estado |
| --- | --- | --- | --- |
| RF-06.01 | Registro manual rápido de ingresos y gastos. | P0 | CONFIRMED |
| RF-06.02 | Registro mediante lenguaje natural y voz. | P0 | CONFIRMED |
| RF-06.03 | Capturar y escanear facturas; extraer monto, fecha, comercio y productos cuando sea posible. | P0 | CONFIRMED |
| RF-06.04 | Confirmar datos ambiguos o incompletos; aplicar además RF-05.08 a cambios de IA. | P0 | CONFIRMED |
| RF-06.05 | API autenticada para asistentes externos. | P0 | CONFIRMED |
| RF-06.06 | Investigar integración con Gemini, según disponibilidad y viabilidad regional. | Investigación prioritaria | PROVISIONAL |
| RF-06.07 | Integración funcional con Alexa, condicionada a PoC. | P1 | PROVISIONAL |
| RF-06.08 | Servidor MCP como posible mecanismo de integración. | Investigación, POC-07 | PROVISIONAL |
| RF-06.09 | Sugerir datos faltantes desde preferencias/historial, marcándolos como sugerencias editables; preguntar solo ante ambigüedad relevante, sin omitir confirmación de cambios de IA. | P0 | CONFIRMED SDD-02B |
| RF-06.10 | Todos los canales usan el mismo motor financiero y contrato de propuesta/confirmación, con revocación de permisos externos. | P0 transversal | CONFIRMED SDD-02B |

Ejemplo de intención: «Registra 800 lempiras de gasolina». Debe interpretarse como propuesta de movimiento y confirmarse antes de persistir si interviene la IA. La interacción de confirmación fuera de la app está pendiente de diseño (DEC-07); la intención es registrar sin abrirla cuando la integración lo permita.

Gemini API y el asistente Gemini del teléfono son superficies diferentes; disponibilidad de una no demuestra integración de la otra. Gemini no es dependencia obligatoria de entrega. No hay integraciones demostradas con Gemini, Alexa ni relojes. La API P0 no implica exigir un asistente específico ni adoptar MCP. Alternativas de transcripción/modelo/cliente: PENDING de PoC en DEC-07/08.

## RF-07 — Gamificación

| ID | Requisito | Prioridad | Estado |
| --- | --- | --- | --- |
| RF-07.01 | Rachas de actividad significativa, experiencia y logros. | P0 | CONFIRMED |
| RF-07.02 | Rangos profesionales con tres niveles internos por rango. | P0 | CONFIRMED |
| RF-07.03 | Jerarquía Aprendiz → Asistente → Analista → Supervisor → Gerente → Director → CEO. | P0 | PROVISIONAL |
| RF-07.04 | El rango CEO requiere al menos un año de gestión financiera constante. | P0, regla de diseño | CONFIRMED |
| RF-07.05 | Personaje original personalizable. | P0 | CONFIRMED |
| RF-07.06 | Atuendos desbloqueables y moneda virtual obtenida por participación y progreso. | P1 | CONFIRMED |
| RF-07.07 | Reconocer hábitos saludables y progreso individual; no premiar riqueza, ingresos altos ni cantidad de transacciones. | Transversal | CONFIRMED |
| RF-07.08 | No penalizar gastos necesarios o emergencias ni implementar pay-to-win. | Transversal | CONFIRMED |
| RF-07.09 | Permitir descensos graduales por inactividad prolongada, conservando logros históricos y accesorios adquiridos. | P0 | CONFIRMED |
| RF-07.10 | Permitir recuperación acelerada al actualizar información y retomar hábitos; separar rango activo de progreso histórico. | P0 | CONFIRMED |
| RF-07.11 | Protección flexible de rachas mediante protectores y modo descanso. | P0 básico; equilibrio pendiente | CONFIRMED SDD-02B |
| RF-07.12 | Reconocer revisiones significativas en días sin movimientos; progresar por constancia y dominio, sin ventaja por volumen de gastos. | Transversal | CONFIRMED SDD-02B |
| RF-07.13 | Evitar mecánicas manipulativas; conservar personalizaciones obtenidas y no supeditar herramientas necesarias al rango. | Transversal | CONFIRMED SDD-02B |

Actividad significativa, XP, protectores, descanso, tiempos intermedios, cómputo del año, descenso y recuperación siguen **PENDING** de equilibrio/aprobación, DEC-09. No asignar valores como aprobados. CEO mantiene al menos un año de gestión continua según reglas por definir; se prueba con tiempo sintético, sin atribuir historia real. Se conservan tres niveles internos y jerarquía provisional de SDD-01. Rango profesional, nivel de acompañamiento y permisos son dimensiones distintas.

## RF-08 — Comunidad

Estado **CONFIRMED**, P1.

| ID | Requisito |
| --- | --- |
| RF-08.01 | Perfiles sociales con privacidad configurable. |
| RF-08.02 | Ligas entre personas de rangos profesionales similares; conservar selección aleatoria dentro de la elegibilidad acordada. SDD-02B amplía «mismo rango» a «rangos similares»; criterio de similitud pendiente. |
| RF-08.03 | Amigos y challenges entre amigos. |
| RF-08.04 | Grupos con metas de ahorro compartidas. |
| RF-08.05 | Mostrar progreso grupal e individual autorizado. |
| RF-08.06 | Competir en hábitos y constancia, no riqueza, ingresos o montos absolutos. |
| RF-08.07 | No exponer automáticamente datos financieros privados en perfiles o clasificaciones. |
| RF-08.08 | Privacidad privada por defecto; compartir información financiera solo mediante autorización específica y revocable. |
| RF-08.09 | No custodiar ni transferir dinero, incluyendo metas grupales. |

Puntuación, emparejamiento, autorización de progreso, duración de ligas y membresías: DEC-10. Una meta grupal no autoriza revelar el saldo individual.

## RF-09 — Cuchumbos

Estado **DEFERRED**, P2; no se incluye en la entrega del hackathon.

| ID | Requisito futuro |
| --- | --- |
| RF-09.01 | Grupos de ahorro rotativo, participantes, cuotas, periodicidad y turnos de entrega. |
| RF-09.02 | Historial de aportaciones y recordatorios. |
| RF-09.03 | Carga de comprobantes de transferencia y verificación manual por responsables autorizados. |
| RF-09.04 | Vitácora no custodiará ni transferirá dinero; interpretar un comprobante mediante IA no valida su autenticidad bancaria. |

## RF-10 — Funcionalidades futuras

Estado **DEFERRED**, P2.

| ID | Requisito futuro |
| --- | --- |
| RF-10.01 | Comparación colectiva y anonimizada de precios de productos e inteligencia de precios basada en facturas. |
| RF-10.02 | Finanzas compartidas entre parejas y capacidades compartidas avanzadas. |
| RF-10.03 | Integraciones adicionales con asistentes y dispositivos inteligentes. |
| RF-10.04 | Modelo futuro freemium, suscripción sin publicidad y personalizaciones premium, incluyendo skins/accesorios. |
| RF-10.05 | Integración de pagos, con alcance por definir. |
| RF-10.06 | No implementar publicidad, suscripciones, cobros ni pagos reales durante el hackathon; respetar no custodia y no pay-to-win. Restricción vigente aunque el dominio comercial sea P2. |
| RF-10.07 | Publicidad no intrusiva y recompensas virtuales mediante anuncios voluntarios como posibilidades futuras; nunca usar información financiera para segmentación publicitaria. La restricción de datos es vigente. |

## RF-11 — Acompañamiento financiero progresivo

Requisito transversal **P0 CONFIRMED** en SDD-02B; diferenciador central. No ocultar una herramienta necesaria por semanas, XP o rango. Especificación verificable en [SPEC-RF11](specs/SPEC-RF11-progressive-guidance.md).

| ID | Requisito |
| --- | --- |
| RF-11.01 | Onboarding adaptativo según objetivos, conocimientos y situación financiera. |
| RF-11.02 | Configuración inicial personalizada según respuestas, sin duplicar cuentas o hechos al reanudar. |
| RF-11.03 | Presentación progresiva de funcionalidades y dashboard adaptativo. |
| RF-11.04 | Misiones financieras pequeñas, relevantes y reutilizables. |
| RF-11.05 | Adaptar el acompañamiento cuando cambie la situación financiera. |
| RF-11.06 | Guardar progreso y permitir continuar posteriormente. |
| RF-11.07 | Al completar una etapa, preguntar si continuar o terminar por hoy. |
| RF-11.08 | Separar rango profesional y nivel de acompañamiento. |
| RF-11.09 | Permitir acceso directo a herramientas financieras necesarias sin esperar semanas de progresión. |
| RF-11.10 | Usar reglas declarativas y prioridades, evitando cientos de combinaciones hardcodeadas. |
| RF-11.11 | La IA recomienda el siguiente paso; no decide permisos, cálculos o progresión. |
| RF-11.12 | Objetivos UX preliminares: gasto 5–15 s, revisión diaria ~1 min, misión 1–3 min, revisión semanal ~5 min. Son PROVISIONAL por validar, no resultados. |

## Requisitos no funcionales y referencias

| ID | Requisito aprobado | Detalle y decisiones abiertas |
| --- | --- | --- |
| RNF-01 | Responsive/mobile-first, PWA y objetivo WCAG 2.2 AA, animaciones moderadas/reduced motion; conexión obligatoria para operaciones financieras, offline informativo y sin finanzas privadas en caché del service worker; notificaciones configurables con descanso. Registro offline DEFERRED. | [DESIGN_SYSTEM](DESIGN_SYSTEM.md); POC-05; DEC-11/12. |
| RNF-02 | Autorización/aislamiento, validación, secretos y logs seguros; consentimiento/propuestas verificables; facturas privadas temporales sin imagen original permanente; exportación y eliminación de datos, revocación externa; no solicitar credenciales bancarias/PAN completo/CVV/PIN. | [SECURITY](SECURITY.md); DEC-02/06/13. |
| RNF-03 | GitHub, revisión y CI/CD; pruebas financieras, seguridad/aislamiento, flujos, accesibilidad/rendimiento; respaldos/restauración comprobables, monitoreo de disponibilidad/errores/costos; ningún despliegue con pruebas críticas fallidas. | [TESTING](TESTING.md), [OPERATIONS](OPERATIONS.md); herramientas candidatas y umbrales pendientes. |
| RNF-04 | Objetivo USD 0, máximo USD 10; local primero, cuotas gratuitas solo verificadas; sin planes de pago o recursos facturables sin autorización explícita. Alertas USD 1/5/8 son propuestas, no límites automáticos. | [OPERATIONS](OPERATIONS.md); DEC-15; costos observados aún no consultados. |

Requisitos externos: [HACKATHON](HACKATHON.md). Los [criterios iniciales](TESTING.md) derivan de invariantes aprobados; no resuelven fórmulas pendientes. La planificación y el orden de validación se mantienen en [ROADMAP](ROADMAP.md).
