# ADR-0001 — Selección provisional de arquitectura

Fecha: 2026-12-16. Estado: **PROVISIONAL**. Fuente: selección provisional aportada por el responsable humano en SDD-01. No es una decisión final de arquitectura.

## Contexto

Vitácora necesita velocidad de desarrollo para el hackathon, precisión financiera, privacidad y una experiencia web/PWA con asistencia y comunidad. No existe aplicación ni validación conjunta del stack.

## Decisión provisional

Registrar el stack completo y los límites conceptuales en [ARCHITECTURE](../ARCHITECTURE.md), que es su fuente de verdad. Priorizar simplicidad, organización por dominios y reglas financieras centralizadas, sin introducir microservicios.

No se eligen versiones, modalidad de base de datos, modelo de IA, esquema físico ni fronteras definitivas entre APIs en este ADR.

## Alternativas

No se ha realizado comparación técnica de alternativas. Si una PoC invalida una selección, documentar opciones y sus costos/seguridad/impacto antes de solicitar decisión humana. No declarar una alternativa descartada sin evidencia.

## Consecuencias y condiciones

- El diseño depende de POC-01/02 y de DEC-01/02/15; reglas monetarias de DEC-03/04/05.
- Toda vía de acceso debe preservar autorización e invariantes, incluida la API de datos.
- IA, archivos y asistentes externos requieren sus propias validaciones y consentimiento.
- El beneficio esperado es reducir complejidad y acelerar desarrollo; no es un resultado demostrado.
- Fallos de compatibilidad o costo pueden exigir revisión; el responsable humano aprueba sustituciones.

## Evidencia y revisión

PoC **no ejecutadas**. No hay métricas, despliegue o permisos de creación verificados en SDD-01. Tras validación autorizada, anexar resultados reproducibles, alternativas y decisión humana. Hasta entonces, conservar PROVISIONAL.

## Seguimiento SDD-02B — 2026-12-16

DEC-01 y DEC-02 continúan pendientes de POC-01/02. Se incorpora como alternativa preferida de investigación el módulo financiero de servidor centralizado, comparado con RPC; no se ha seleccionado arquitectura definitiva. NUMERIC/cadenas y decimal exacto son preferencia técnica para validar, no migraciones aprobadas. Políticas de producto, presupuesto y memoria/confirmación se consolidan en el [registro vigente](README.md). Versiones Node/CLI observadas y ausencia de Docker/Finch en PATH no equivalen a prueba de backend. Ninguna PoC ejecutada ni decisión final sustituyen este ADR.
