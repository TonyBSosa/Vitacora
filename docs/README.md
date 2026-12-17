# Documentación de Vitácora — Consolidación SDD-02B

Fecha de consolidación: **2026-12-16**. Fuentes de decisiones de producto: solicitudes humanas SDD-01 y SDD-02B. La auditoría SDD-02 conserva su diagnóstico histórico; SDD-02B registra respuestas y propuestas, sin reescribir la auditoría. **No existe implementación de la aplicación ni PoC ejecutada en esta etapa**.

## Estados y trazabilidad

| Estado | Significado |
| --- | --- |
| CONFIRMED | Decisión o requisito aprobado por el responsable humano; no implica implementación ni validación técnica. |
| PROVISIONAL | Propuesta o selección provisional, sujeta a aprobación final o evidencia técnica. |
| PENDING | Decisión, detalle o verificación pendiente. |
| DEFERRED | Capacidad pospuesta; fuera de la entrega del hackathon. |

La ejecución se registra aparte: no iniciada, en curso, verificada con evidencia o bloqueada. Hoy los requisitos de producto están **no implementados** y las PoC **no ejecutadas**. Las comprobaciones históricas de herramientas no certifican permisos para futuros recursos.

Para cada decisión se indica además **aprobación humana pendiente**, **PoC pendiente**, **propuesta técnica preferida** o **fuera del hackathon**. CONFIRMED puede aplicarse al producto mientras sus parámetros siguen PENDING; no cerrar DEC-01/02 por existir documentación oficial. Los números de pruebas/costos que se propongan no son resultados medidos ni autorizaciones para gastar.

IDs: `RF-xx` y `RF-xx.yy` para requisitos funcionales; `RNF-xx` para calidad; `HACK-xx` para entrega; `POC-xx`, `DEC-xx`, `RISK-xx`, `CA-...` y `ADR-xxxx` para validación, decisiones, riesgos, aceptación y arquitectura. Mantener IDs al revisar documentos.

## Mapa y fuente de verdad

| Documento | Responsabilidad |
| --- | --- |
| [PRODUCT_VISION](PRODUCT_VISION.md) | Problema, público, valor y principios de producto. |
| [REQUIREMENTS](REQUIREMENTS.md) | Catálogo de requisitos, prioridades y límites funcionales. |
| [HACKATHON](HACKATHON.md) | Obligaciones externas, evidencias y criterios de evaluación. |
| [ARCHITECTURE](ARCHITECTURE.md) | Stack provisional, límites técnicos y validación pendiente. |
| [DATA_MODEL](DATA_MODEL.md) | Modelo conceptual y precisión financiera; sin esquema definitivo. |
| [DESIGN_SYSTEM](DESIGN_SYSTEM.md) | Marca, experiencia y accesibilidad. |
| [SECURITY](SECURITY.md) | Privacidad, amenazas y controles requeridos. |
| [TESTING](TESTING.md) | Estrategia de evidencia y criterios de aceptación iniciales. |
| [OPERATIONS](OPERATIONS.md) | Entorno conocido, costos y operación por definir. |
| [ROADMAP](ROADMAP.md) | Secuencia propuesta, dependencias, riesgos y cierre de etapa. |
| [specs](specs/README.md) | Planes de PoC y futuras especificaciones. |
| [decisions](decisions/README.md) | Decisiones abiertas, contradicciones y ADR. |
| [AGENTS](../AGENTS.md) | Reglas de trabajo para agentes. |

Plantillas: [especificación funcional](templates/FEATURE_SPEC.md), [ADR](templates/ADR.md), [PoC](templates/POC.md), [criterios de aceptación](templates/ACCEPTANCE_CRITERIA.md).

## Inspección inicial y límites de evidencia

- Rama `main`, sin commits ni archivos rastreados al inicio. Existían `README.md`, `LICENSE`, `INFORME-AWS-MCP.md` y cinco archivos en `.codex-diagnostics/` (diagnósticos y scripts de herramientas, no código de producto).
- Sin código de aplicación, manifiestos de dependencias, pruebas de aplicación, módulos académicos ni instrucciones locales `AGENTS.md` previas en el repositorio inspeccionado.
- Se revisaron README, texto y huella de LICENSE y el informe existente. AGPL-3.0-only permanece aprobada; el archivo LICENSE se conserva íntegro.
- El [informe histórico de AWS MCP](../INFORME-AWS-MCP.md) documenta comprobaciones de CLI y el bloqueo de Windows. No se repitieron operaciones AWS ni se ejecutaron sus scripts en SDD-01.
- La disponibilidad pública del repositorio, permisos efectivos de despliegue, cuotas, costos y funcionamiento del stack no se comprobaron.

Los pendientes se centralizan en [decisions](decisions/README.md). Los riesgos y el siguiente paso propuesto están en [ROADMAP](ROADMAP.md). Esta etapa termina con revisión humana; no autoriza la siguiente.

Estado vigente y preparación: [informe SDD-02B](SDD02B_REPORT.md). Historial conservado: [cierre SDD-01](SDD01_REPORT.md) y [auditoría SDD-02](SDD02_AUDIT.md). Los inventarios, prioridades ambiguas y pendientes citados en esos informes corresponden a sus fechas; el registro vigente está en [decisions](decisions/README.md).
