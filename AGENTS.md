# Instrucciones para agentes — Vitácora

Aplican a Codex, Antigravity y cualquier otro agente que trabaje en este repositorio. Fuentes: solicitudes humanas SDD-01 y SDD-02B, 2026-12-16. Licencia: **AGPL-3.0-only**; conservar [LICENSE](LICENSE) sin modificaciones.

## Antes de trabajar

1. Leer [README](README.md), el [índice documental](docs/README.md), [visión](docs/PRODUCT_VISION.md), [requisitos](docs/REQUIREMENTS.md), [roadmap](docs/ROADMAP.md), [consolidación SDD-02B](docs/SDD02B_REPORT.md) y los documentos del dominio afectado.
2. Revisar rama, estado de Git, cambios existentes, especificaciones y [decisiones](docs/decisions/README.md). Preservar el trabajo del usuario; no sobrescribirlo ni revertirlo sin autorización.
3. Distinguir decisión aprobada de funcionalidad implementada y tecnología validada. Aplicar los estados definidos en el índice documental.
4. Identificar contradicciones. Consultar al responsable humano cuando afecten alcance, finanzas, privacidad, arquitectura o prioridades; no modificar requisitos unilateralmente. Registrar incertidumbres y dependencias sin inventar respuestas.

## Spec-Driven Development

Seguir: especificación → criterios de aceptación → diseño técnico → plan de implementación → implementación → pruebas → revisión → actualización documental.

- Usar IDs estables de requisitos; no reutilizar IDs retirados. Vincular especificación, criterios, pruebas y evidencia.
- Usar las [plantillas](docs/templates/FEATURE_SPEC.md); formular criterios verificables antes de implementar. Los criterios propuestos requieren revisión si fijan reglas aún pendientes.
- Trabajar en cambios pequeños y revisables. Respetar P0/P1/P2 y las decisiones humanas; cualquier cambio de alcance necesita aprobación.
- Documentar decisiones arquitectónicas relevantes mediante [ADR](docs/templates/ADR.md), incluyendo alternativas y evidencia.
- Ejecutar las pruebas pertinentes al cambio y registrar qué se verificó, con qué resultado y qué quedó pendiente. No declarar completado sin evidencia.
- No introducir dependencias innecesarias. Evaluar compatibilidad técnica, licencia, seguridad y costo antes de proponerlas.

## Protección del producto y los datos

- Respetar las reglas financieras de [REQUIREMENTS](docs/REQUIREMENTS.md) y [DATA_MODEL](docs/DATA_MODEL.md). La IA no calcula ni determina saldos como fuente de verdad.
- Cumplir [SECURITY](docs/SECURITY.md). No exponer secretos, identificadores de cuentas ni datos financieros privados en archivos, logs o reportes.
- Usar exclusivamente datos sintéticos en pruebas, capturas, demostraciones y fixtures. No usar datos financieros reales.
- No solicitar ni almacenar credenciales bancarias, números completos de tarjetas, CVV o PIN.
- No usar JavaScript `Number` para cálculos monetarios; respetar el [contrato preliminar](docs/DATA_MODEL.md) y distinguir propuestas de redondeo de reglas aprobadas.
- Todo cambio de movimientos mediante IA requiere confirmación explícita vinculada a una propuesta específica, inmutable, versionada y de uso único. Sugerir un dato no equivale a confirmarlo.
- Respetar el acompañamiento progresivo P0: el nivel de acompañamiento no controla permisos ni bloquea herramientas financieras necesarias.
- No declarar integradas Gemini, Alexa, relojes u otras tecnologías sin demostración reproducible.
- No eludir controles de seguridad de Windows para habilitar herramientas.
- Conservar requisitos de licencia y originalidad de activos. Las referencias visuales no autorizan copiar marcas o personajes.

## Autorización y límites

- No desplegar, hacer push o merge sin autorización humana explícita para esa acción. No cambiar la visibilidad del repositorio sin autorización.
- SDD-01 autoriza solo documentación: no implementar la aplicación, instalar dependencias, ejecutar PoC, crear recursos AWS, modificar la licencia, hacer commits, push, merge ni despliegues.
- Al terminar SDD-01, detenerse y esperar aprobación humana. **No avanzar automáticamente a SDD-02.** Estas restricciones de etapa no sustituyen futuras instrucciones explícitas del usuario.
- SDD-02B autoriza consolidación documental, `.gitignore`, saneamiento público y preservación privada. No autoriza implementar, instalar, ejecutar PoC/inferencias facturables, aprovisionar ni desplegar. Detenerse tras entregar el informe.
- El objetivo de gasto es USD 0 y el máximo USD 10; no constituye autorización para planes de pago, recursos facturables o inferencias. Verificar precios, cuotas y créditos y obtener autorización explícita antes de esas acciones. Los umbrales USD 1/5/8 son alertas propuestas, no límites automáticos.
- Preservar los originales privados en rutas excluidas. No publicar `.private/`, `.codex-diagnostics/`, secretos o estado local. Revisar candidatos con Git sin realizar commits en esta etapa.
- Informar archivos cambiados, comprobaciones, errores, limitaciones y trabajo pendiente con precisión.

## Mantenimiento documental

Mantener el README en inglés y la documentación interna en español. Usar referencias cruzadas en lugar de copiar reglas entre archivos. Los términos oficiales del hackathon prevalecen sobre resúmenes locales. Incorporar buenas prácticas de módulos académicos cuando estén disponibles; no convertir exigencias académicas particulares en obligaciones del concurso.
