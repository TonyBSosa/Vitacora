# SPEC-<ID> — <Funcionalidad>

Plantilla: completar sin confundir campos pendientes con decisiones aprobadas.

- Estado de decisión: CONFIRMED / PROVISIONAL / PENDING / DEFERRED.
- Ejecución: no iniciada / en curso / verificada con evidencia / bloqueada.
- Fecha, responsable humano y revisión: PENDING.
- Fuente y requisitos vinculados: RF-..., RNF-..., HACK-...
- Prioridad aprobada: P0 / P1 / P2 / PENDING.

## Problema, usuario y resultado esperado

Describir necesidad, contexto y beneficio esperado sin atribuir resultados medidos inexistentes.

## Alcance y exclusiones aprobadas

Precisar flujo principal, alternativos, errores, permisos, confirmaciones y límites. Separar propuestas nuevas de requisitos confirmados; cualquier cambio de alcance necesita decisión humana.

## Criterios de aceptación

Vincular [criterios](ACCEPTANCE_CRITERIA.md) con IDs estables, entradas y resultados esperados. Identificar fórmulas o umbrales pendientes antes de implementar.

## Diseño técnico propuesto

Responsabilidades, contratos, datos, integridad monetaria, autorización, consentimiento, accesibilidad, offline y dependencias. Referenciar ADR pertinentes sin duplicarlos. Indicar alternativas y validación necesaria.

## Plan de implementación

Incrementos pequeños y revisables; dependencias; migración y reversión si corresponde. No incluir código de aplicación en una etapa que solo autoriza documentación.

## Plan de pruebas y evidencia

Casos positivos/negativos, duplicados, aislamiento, datos sintéticos, pruebas pertinentes y ubicación futura de evidencia. Especificar qué se considera no probado.

## Seguridad, costos y operación

Datos procesados, secretos, límites externos, costo estimado frente a real, permisos y efectos de disponibilidad. No fijar precios o recursos no verificados.

## Decisiones abiertas y revisión

Referencias DEC-..., riesgos y bloqueos. Registrar aprobación humana con fecha solo cuando ocurra. Al cerrar, enlazar implementación, resultados, errores y documentación actualizada; no marcar completado sin evidencia.
