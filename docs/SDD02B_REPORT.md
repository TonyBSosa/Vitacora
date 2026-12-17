# SDD-02B — Consolidación de decisiones y preparación técnica

Fecha: **2026-12-16**. Repositorio: `D:/Vitacora`, rama `main`. Fuente de aprobación: solicitud humana SDD-02B. Esta etapa actualiza documentación y prepara el repositorio; **no es otra auditoría general, implementación ni ejecución de PoC**.

## 1. Resumen ejecutivo

Se incorporaron las decisiones posteriores a SDD-02: HNL/USD y cambio híbrido, reglas financieras explícitas, proyecciones personalizadas, memoria/confirmaciones de IA, acompañamiento progresivo P0, protección de rachas, privacidad por defecto, operación financiera online, imágenes de factura temporales, presupuesto y capacidad disponible. El objetivo sigue siendo **P0 + P1 completo**, sin recorte silencioso.

DEC-01 y DEC-02 siguen **pendientes de validación experimental**. Decimal exacto/NUMERIC/cadenas es preferencia técnica; precisión/redondeo y valoración propuestas no se marcan aprobadas. Se conservan los informes SDD-01/02 y se enlazan como historia, sin reinterpretar su veredicto como una prueba técnica nueva.

**Preparación de POC-01: documental y condicionada; aún no lista para ejecución inmediata.** Ya tiene subfases local/cloud, procedimientos, criterios y gate financiero. Falta autorizar su ejecución y habilitar un runtime permitido: Docker y Finch no se encontraron en PATH de esta sesión. También debe congelarse la ficha de paquetes/adaptador antes de instalar. Cloud requiere verificación y autorización separadas. No hace falta resolver Alexa, pagos P2 o todas las fórmulas bancarias para comenzar un preflight/local acotado autorizado.

## 2. Archivos creados, modificados y preservados

**Nuevos públicos:** [.gitignore](../.gitignore), [SPEC-RF11](specs/SPEC-RF11-progressive-guidance.md), [POC_PROTOCOL](specs/POC_PROTOCOL.md) y este informe.

**Original privado nuevo:** copia exacta del informe AWS MCP anterior en `.private/sdd02b-originals/INFORME-AWS-MCP.original.md`, excluida de Git. No se publica ni se elimina el original.

**25 archivos preexistentes modificados:**

- Raíz: [AGENTS](../AGENTS.md), [README](../README.md) —conservado en inglés— y [INFORME-AWS-MCP](../INFORME-AWS-MCP.md) —versión pública saneada—.
- `docs/`: [ARCHITECTURE](ARCHITECTURE.md), [DATA_MODEL](DATA_MODEL.md), [DESIGN_SYSTEM](DESIGN_SYSTEM.md), [HACKATHON](HACKATHON.md), [OPERATIONS](OPERATIONS.md), [PRODUCT_VISION](PRODUCT_VISION.md), [README](README.md), [REQUIREMENTS](REQUIREMENTS.md), [ROADMAP](ROADMAP.md), [SECURITY](SECURITY.md) y [TESTING](TESTING.md).
- Decisiones: [índice](decisions/README.md) y seguimiento añadido al [ADR-0001](decisions/ADR-0001-provisional-architecture.md), manteniéndolo provisional.
- Especificaciones: [índice](specs/README.md) y los siete planes POC-01/02/03/04/05/06/07.
- Plantilla [POC](templates/POC.md), ampliada con versiones/preflight/gates y límites de autorización.

**11 archivos preservados sin cambios:** LICENSE, SDD01_REPORT, SDD02_AUDIT, las otras tres plantillas y los cinco diagnósticos originales. Se compara su SHA-256 y el de la copia privada con el original previo. No se borraron archivos preexistentes ni datos privados.

## 3. Matriz actualizada DEC-01 a DEC-17

Esta tabla resume el estado al cierre; el [registro canónico](decisions/README.md) contiene aprobación, parámetros pendientes y evidencia de salida. CONFIRMED se refiere a producto/política, no a implementación o aprobación definitiva de todos sus detalles.

| ID | Consolidación | Estado / pendiente principal |
| --- | --- | --- |
| DEC-01 | Plataforma y módulo financiero de servidor, comparado con RPC. | PENDING de POC-01/02; arquitectura no definitiva. |
| DEC-02 | Better Auth, sesiones/recuperación, RLS y rutas privilegiadas. | PENDING de POC-02; no login/aislamiento demostrado. |
| DEC-03 | HNL/USD, moneda principal, histórico y FX híbrido; decimal exacto sin Number. | Producto CONFIRMED; NUMERIC/cadenas preferidos y parámetros M-01..08 pendientes. |
| DEC-04 | Instrumentos/clases, recurrencia auto/manual, conciliación y garantías transaccionales. | Requisitos CONFIRMED; reglas de imputación/calendario y mecanismos pendientes. |
| DEC-05 | Horizontes personalizados, calendarios, capacidad/metas, motor común y alertas preventivas. | CONFIRMED; fórmulas y exclusión de ingresos inciertos no aprobadas definitivamente. |
| DEC-06 | Memoria estructurada editable/eliminable, contexto mínimo, confirmación específica/versionada/única. | Política CONFIRMED; modelo/región/retención/vencimiento pendientes. Bedrock candidato. |
| DEC-07 | Canales con motor común, sugerencias editables y API autenticada. | CONFIRMED producto; clientes/scopes/emisor y Gemini/Alexa/MCP por validar. |
| DEC-08 | Transcripción/extracción con aclaración relevante y confirmación. | Flujo CONFIRMED; proveedor/versiones/corpus/costos pendientes. |
| DEC-09 | Constancia/dominio, CEO anual, revisión sin movimientos, descanso/protectores, historia y clay. | Principios CONFIRMED; XP, descenso/recuperación y equilibrio pendientes. |
| DEC-10 | Ligas de rangos similares, amigos/desafíos/metas; privado por defecto y no custodia. | CONFIRMED; similitud/puntuación/duración/permisos concretos pendientes. |
| DEC-11 | Dashboard progresivo, paleta, responsive y objetivo WCAG 2.2 AA/reduced motion. | CONFIRMED objetivo; Plus Jakarta Sans candidata y mockups/navegación pendientes. |
| DEC-12 | Finanzas online, offline informativo y sin caché SW privada; avisos configurables con descanso. | Política CONFIRMED; registro offline DEFERRED, canal y matriz por probar. |
| DEC-13 | Facturas temporales sin original permanente, exportación/borrado, revocación y datos sintéticos. | Política CONFIRMED; plazos/mecanismo y auditoría/retención pendientes. |
| DEC-14 | GitHub/revisión/CI/CD, pruebas y restore/monitoreo; no deploy con pruebas críticas fallidas. | Política CONFIRMED; herramientas candidatas, checks/RPO/RTO/responsables pendientes. |
| DEC-15 | Objetivo USD 0, máximo USD 10 y local primero, sin autorización implícita de pago/recursos. | Política CONFIRMED; alertas 1/5/8 PROVISIONAL, cuotas/precios/permisos efectivos por verificar. |
| DEC-16 | 4–6 h/día, objetivo P0+P1, contingencia explícita y nuevo RF-11 P0. | CONFIRMED; calendario/profundidad detallada y activación de contingencia requieren revisión. |
| DEC-17 | Freemium/anuncios no intrusivos/personalizaciones futuros; sin finanzas para segmentación ni publicidad/cobros/pagos durante hackathon. | Límites CONFIRMED; capacidades comerciales DEFERRED. |

## 4. Nuevos requisitos y trazabilidad

Se conservan **los 73 subrequisitos iniciales**; el catálogo contiene **98 entradas con ID**, incorporando **25 nuevas**, incluidas propuestas identificadas explícitamente. No se presentan las 98 como reglas definitivamente aprobadas.

| IDs añadidos | Cantidad | Fuente y trazabilidad |
| --- | --- | --- |
| RF-04.06 a RF-04.08 | 3 | DEC-05: horizontes/calendarios; clasificación de ingresos inciertos sigue PROVISIONAL. |
| RF-05.09 a RF-05.10 | 2 | DEC-06: memoria y acompañamiento/explicaciones con autoridad limitada de IA. |
| RF-06.09 a RF-06.10 | 2 | DEC-07/08: sugerencias visibles y motor común por canal. |
| RF-07.11 a RF-07.13 | 3 | DEC-09: protectores/descanso, revisión sin movimientos y no manipulación. |
| RF-08.08 a RF-08.09 | 2 | DEC-10: privado por defecto, permiso específico y no custodia/transferencia. |
| RF-10.07 | 1 | DEC-17: posibilidades publicitarias P2 y prohibición vigente de segmentación financiera. |
| RF-11.01 a RF-11.12 | 12 | Nuevo acompañamiento P0 y objetivos UX preliminares; [SPEC-RF11](specs/SPEC-RF11-progressive-guidance.md), CA-GUIDE-01 a CA-GUIDE-08. |

RNF-01/02/03 se refinan y se añade RNF-04 para presupuesto/autorizaciones. Se conservan los IDs CA existentes y VF-01 a VF-06; HACK-11 explicita revisión humana de elegibilidad/originalidad según términos, sin afirmar que esté satisfecha.

El acompañamiento no usa rango como permiso ni espera temporal para herramientas necesarias. Configuración, dashboard y misiones se adaptan con reglas declarativas; cerrar etapa permite continuar o terminar. Los tiempos 5–15 s/~1 min/1–3 min/~5 min son objetivos por validar, sin mediciones realizadas.

## 5. Contrato monetario y financiero preliminar

Fuente única de detalle: [DATA_MODEL](DATA_MODEL.md). HNL/USD, histórico y aritmética exacta están aprobados; la fuente automática de tasa no bloquea MVP. NUMERIC/cadenas es preferencia técnica, no esquema implementado.

Se documentaron **propuestas** NUMERIC(20,2) para importes iniciales, NUMERIC(28,12) para tasas, dirección destino/origen, multiplicación para conversión, HALF_UP al importe destino y separación de valor histórico/informativo. Ninguno de esos parámetros se da por aprobado; también falta política de signos/límites/fechas y valoración. No se utilizan tasas reales en los ejemplos ni se inventan fórmulas bancarias.

El catálogo distingue ingresos, gastos, transferencias, compras/pagos de tarjeta, préstamos, ahorros, reembolsos, ajustes y previstos/flotantes. Recurrencia automática es una regla determinista previamente configurada; no autoriza una modificación nueva de IA sin confirmación. Describir esa frontera evita una contradicción entre automatización y confirmación.

Hay **15 oráculos sintéticos documentales** construidos con aritmética independiente del futuro código en [TESTING](TESTING.md). Incluyen suma exacta, transferencia/fallo, compra/pago, cargos separados, conversión, redondeo condicionado, idempotencia, concurrencia, respuesta perdida, conciliación y escenario sin escritura real. No son resultados de ejecución ni fórmulas bancarias aceptadas por un proveedor.

El ejemplo de déficit temporal muestra que un cierre positivo no elimina un faltante previo. Fórmula de capacidad, tratamiento de metas/obligaciones/flotantes y propuesta de excluir ingresos inciertos siguen pendientes de aprobación.

## 6. Decisiones humanas todavía pendientes

- Autorizar ejecución de POC-01 local y habilitación/instalación de runtime/dependencias; elegir ubicación/fixture y completar versiones exactas. No volver a pedir HNL/USD o el máximo ya aprobados.
- Autorizar por separado recursos/deploy/inferencias cloud tras verificar permisos, cuotas, créditos y precios. Definir lote/tope por prueba y período del máximo USD 10, sin presumir reinicio mensual.
- Aprobar parámetros M-01 a M-08 y reglas/casos financieros que dependan de ellos antes de probar/implementar el dominio correspondiente; no todos bloquean el preflight local.
- Aprobar clasificación recibido/previsto/incierto, fórmula de capacidad, quincenas y profundidad base/avanzada.
- Aprobar duración de propuestas, memoria/contexto y tratamiento de revocación en curso; elegir modelo/región y proveedor de voz cuando corresponda.
- Aprobar plazos T-IMG/T-DELETE y mecanismo confiable de eliminación antes de POC-04. Propuesta: vencimiento lógico 15 min y borrado físico ≤60 s tras disparador, peor caso 16 min para abandono; no plazo ya configurado.
- Equilibrar XP/descanso/protectores/recuperación y catálogo de misiones; concretar similitud/privacidad de ligas sin riqueza como métrica.
- Aprobar mockups/navegación y tipografía final; WCAG 2.2 AA es objetivo aprobado, no conformidad demostrada.
- Definir responsables, RPO/RTO, retención/restauración y notificaciones/horarios; revisar profundidad y activación de contingencia sin recortar silenciosamente.

## 7. Riesgos actualizados

Los once IDs anteriores se preservan en [ROADMAP](ROADMAP.md). RISK-01 ahora incluye un bloqueo local observado de runtime; RISK-02 ya tiene presupuesto, pero no permisos/costos efectivos; RISK-03/04 siguen sin validar precisión/aislamiento; RISK-07 reduce alcance por online obligatorio, sin control ya probado; RISK-09 continúa alto con capacidad conocida y RF-11.

Se agregan RISK-12 (publicación de diagnósticos), RISK-13 (borrado/carga tardía/copias de imágenes) y RISK-14 (complejidad/bloqueo por acompañamiento). La clasificación es cualitativa; documentación o `.gitignore` no equivalen a mitigación experimental completa. P2 comercial no bloquea PoC de plataforma.

## 8. Preparación del repositorio

Se creó `.gitignore` para diagnósticos, originales privados, secretos/entornos, estado local, logs/dumps, dependencias y artefactos. Se probaron diez rutas privadas/de artefactos como excluidas y diez ejemplos de configuración/migración/lockfile/entorno saneado/fixture como **no excluidos**. No se alteró LICENSE, historial, visibilidad o remoto.

El informe AWS MCP público se saneó; su original privado coincide íntegramente con el archivo previo. Los cinco diagnósticos originales permanecen intactos e ignorados. El identificador observado en SDD-02 permanece solo en evidencia privada, sin reproducirse aquí; no se afirma que una cuenta haya sido comprometida.

Revisión de candidatos: archivos visibles para una selección pública saneada, no un commit ni certificación del remoto. Se revisan patrones sensibles y enlaces antes de cerrar. Una coincidencia numérica de una tasa sintética en TESTING se distingue de un identificador; el escaneo no sustituye revisión contextual ni garantiza ausencia universal de secretos. `.gitignore` no cifra los originales ni modifica contenido remoto previamente publicado, que no se consultó.

Estado Git previsto y comprobable al cierre: `main`, sin archivos rastreados; `.gitignore`, AGENTS, INFORME-AWS-MCP, LICENSE, README y docs sin seguimiento; `.private/` y `.codex-diagnostics/` ignoradas. No se realizó git add ni commit.

## 9. Calendario revisado

Capacidad confirmada: **4–6 h/día**. Plan entre 17 dic y 15 ene: **120–180 h** si se dispone de esa dedicación todos los días. Reserva 8–15 ene: **32–48 h**, dejando **88–132 h** hasta 7 ene para preparación/construcción. Es cálculo de capacidad, no productividad medida ni garantía de entrega.

| Ventana | Resultado propuesto |
| --- | --- |
| 17–19 dic | Runtime/autorizaciones, POC-01/02/VF acotados, reglas mínimas y dirección visual. |
| 20–26 dic | Núcleo financiero y acompañamiento P0, con casos aprobados. |
| 27 dic–2 ene | Proyecciones, IA/memoria, captura y PWA/API; consolidar progresión. |
| 3–7 ene | Integración y objetivo P1 completo, Alexa si resulta viable; revisar contingencia. |
| 8–11 ene | Pruebas, seguridad, accesibilidad/rendimiento, restore y correcciones visuales. |
| 12–13 ene | Video, artículo, costos, README real y evidencia de Toolkit. |
| 14–15 ene | Simulacro, acceso/enlaces y publicación autorizada con contingencia. |

No se cambia la fecha límite externa ni se consume automáticamente la reserva si se retrasa la preparación. Objetivo completo se mantiene, con riesgo explícito; decisiones de profundidad/contingencia se elevan en hitos. Operación durante evaluación y su capacidad/presupuesto requieren responsable.

## 10. Preparación y aceptación de POC-01

Plan completo: [POC-01](specs/POC-01-amplify.md). Protocolo/versiones compartidos: [POC_PROTOCOL](specs/POC_PROTOCOL.md). Orden de las siete: **01 → 02 → 05 → 03 → 04 → 07 → 06**.

| Criterio | Evidencia exigida, todavía no obtenida |
| --- | --- |
| CA-POC-01-01 | Versiones/digest/scripts congelados, build/arranque y tres ciclos local stop/run preservando fixture. |
| CA-POC-01-02 | Solo fase C: URL real accesible y persistencia, desde cliente independiente; no inferirlo de éxito local. |
| CA-POC-01-03 / VF-01 | Diez valores exactos de ida/vuelta y oráculos básicos, sin Number ni discrepancias; redondeo condicionado a aprobación. |
| CA-POC-01-04 | Toolkit usado, cuotas/permisos/costos L/C separados y material sin secretos. |
| CA-POC-01-05 | Migración sintética fallida sin efectos parciales de ese archivo; estado previo y recuperación documentados. |

Conteos/parámetros técnicos son propuestas de aceptación revisables antes de ejecutar. VF-02 a VF-06 continúan en POC-02 con aislamiento y arquitectura transaccional; no se declara un gate financiero pasado por documentar sus casos.

## 11. Bloqueadores reales y límites de conocimiento

**Observado en preparación local:** Git 2.52.0.windows.1, AWS CLI 2.43.2, Node 24.14.0 y npm 11.9.0 responden a versión. Docker y Finch no se encontraron en PATH; no se inspeccionó instalación fuera de PATH ni daemon. Es un bloqueo de la ruta documentada hasta habilitarlo, no una prueba de que haya que instalar un producto específico.

**Autorización ausente:** ejecución de PoC, instalación/habilitación del sistema/dependencias y cualquier recurso/deploy/inferencia facturable. La tarea actual las prohíbe; no se eluden sus límites por ser reversibles o baratas.

**Pendiente de preflight:** parche/framework/adaptador/SDK/digest exactos y compatibilidad; credenciales/permisos efectivos, cuotas, créditos y precios cloud no consultados. El costo máximo aprobado no demuestra acceso ni un corte automático. AWS MCP sigue bloqueo histórico, no requisito general de CLI.

**Bloqueos por subprueba:** fórmulas/parámetros para conversiones/operaciones bancarias, modelo y presupuesto IA para POC-03, plazos/barrido de borrado para POC-04 y emisor/scopes/dispositivo para POC-07/06. No se exige resolverlos todos para arrancar un preflight local acotado de POC-01.

## 12. Verificación y siguiente paso recomendado

Verificación de cierre realizada: **35 archivos candidatos**, incluidos 33 Markdown; **225 enlaces locales válidos**, sin enlaces públicos que dependan de archivos privados; 98 entradas funcionales sin IDs duplicados, con los 73 iniciales conservados; 17 filas DEC y siete planes de PoC con sus secciones requeridas. Diez rutas privadas/de artefactos se ignoran y diez ejemplos necesarios permanecen publicables. Revisión contextual de patrones sensibles sin secretos o identificadores detectados entre los candidatos; no es garantía universal ni inspección remota.

Los once archivos preservados coinciden por SHA-256 con el inicio, y la copia privada coincide con el informe original previo al saneamiento. LICENSE no cambió. El control de formato Git de los 35 candidatos, incluidos los no rastreados mediante diff --no-index --check, no reportó incidencias. No se ejecutaron pruebas del producto o PoC para obtener estas verificaciones.

Recomendación: revisar este resultado y **autorizar explícitamente la subfase local/preflight de POC-01 y el runtime permitido**, con congelación de versiones y revisión del fixture antes de instalar. Después, y solo por separado, evaluar/autorizar cloud con recursos/costo concretos. La arquitectura se decidirá con POC-01/02, no por aceptar este informe.

No se implementaron funcionalidades, instalaron dependencias, ejecutaron PoC/inferencias, crearon recursos, desplegaron servicios, realizaron commits/push/merge, cambiaron credenciales o visibilidad ni modificó LICENSE. **SDD-02B termina aquí y espera aprobación humana.**
