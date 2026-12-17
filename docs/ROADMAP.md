# Roadmap, riesgos y calendario — SDD-02B

Objetivo **CONFIRMED**: P0 + P1 completo, incluyendo acompañamiento progresivo RF-11 como P0 central. Dedicación **4–6 horas diarias**. Calendario/asignación **PROVISIONAL**, sin autorización para implementar/ejecutar PoC. Cierre externo: **15 enero 2027, 11:59 PM PT**, según [HACKATHON](HACKATHON.md).

## Capacidad y alcance

Entre 17 dic y 15 ene inclusive hay 30 días: **120–180 horas** si se dispone de la dedicación indicada cada día. Reservar 8–15 ene (8 días, **32–48 h**) para pruebas/seguridad, material y publicación deja 17 dic–7 ene (22 días, **88–132 h**) para preparación y construcción. No se atribuye capacidad humana adicional a Codex/Antigravity.

La auditoría previa estimaba 150–240 h orientativas para el alcance anterior, sin calibración experimental; RF-11 añade trabajo. La capacidad ahora conocida no elimina RISK-09. Mantener objetivo completo, revisar hitos y presentar contingencia explícita; no prometer cumplimiento ni recortar requisitos silenciosamente.

P0/P1/P2 canónicos: [REQUIREMENTS](REQUIREMENTS.md). Educación/atuendos/moneda y comunidad siguen P1; registro financiero offline, Cuchumbos, precios colectivos y monetización son posteriores. Alertas/proactividad están aprobadas funcionalmente, pero prioridad de canales, infraestructura y fórmula avanzada no se asignan unilateralmente.

## Camino crítico y orden de PoC

Runtime/versiones/autorización → POC-01 local/plataforma y VF-01 → POC-02 identidad/aislamiento/transacción y VF-02..06 → finanzas confirmadas → proyecciones y acompañamiento/IA → captura/API → progresión y comunidad → endurecimiento y entrega.

Orden aprobado de preparación: **POC-01, POC-02, POC-05, POC-03, POC-04, POC-07, POC-06**. Diseño/mockups y catálogo de misiones comienzan pronto. Modelo/voz pueden investigarse documentalmente antes, sin inferencias o recursos. No depender de terminar Alexa para aceptar el motor financiero.

## Calendario propuesto

| Fecha | Objetivo / puerta de revisión | Reserva o dependencia |
| --- | --- | --- |
| 16 dic | Cierre SDD-02B, revisión humana de planes y bloqueo de runtime. | Documentación solamente. |
| 17–19 dic | Autorizar/habilitar runtime, congelar versiones, POC-01/02 y VF acotados; decisiones monetarias y dirección visual. | Hoy no hay Docker/Finch en PATH; si se retrasa la puerta, revisar calendario. |
| 20–26 dic | Núcleo financiero y acompañamiento P0: cuentas/instrumentos, movimientos, corrección/conciliación, recurrencias, presupuestos/metas y primeras misiones. | Contrato/catálogo aprobados; gates antes de escrituras. |
| 27 dic–2 ene | Proyecciones/simulaciones, IA/contexto/memoria, texto/voz/facturas, PWA y API; consolidar progresión. | Plazos de imágenes, modelo/costos y contrato externo antes de sus PoC. |
| 3–7 ene | Integración y objetivo P1 completo: educación, economía virtual/atuendos, ligas/amigos/desafíos/metas grupales; Alexa solo si viable. | Revisar capacidad y alcance; no iniciar integración incierta al cerrar esta ventana. |
| 8–11 ene | **4 días / 16–24 h:** pruebas financieras, aislamiento, borrado, accesibilidad/rendimiento, recuperación y ajustes visuales. | Congelar funciones nuevas; no desplegar con pruebas críticas fallidas. |
| 12–13 ene | **2 días / 8–12 h:** video, artículo, README ejecutable real, costos y evidencia de Toolkit. | Guion/notas desde desarrollo. |
| 14–15 ene | **2 días / 8–12 h:** simulacro, enlaces, acceso público, publicación autorizada y contingencia. | No dejar el primer despliegue para el último día. |
| Evaluación posterior | Mantener app accesible y revisar errores/pausas/costos. | Responsable, presupuesto/período y mecanismo por confirmar. |

Revisiones recomendadas 19 dic, 26 dic y 2 ene: evidencia, consumo y pendiente real. Ante una puerta fallida, presentar alternativa/cambio explícito sin consumir automáticamente reservas ni cambiar P1 a P2.

## Mínimo competitivo como contingencia

Recorrido completo de gestión individual precisa, acompañamiento adaptativo retomable, registro multicanal confirmable, proyección comprensible, progresión/avatar y un recorrido social autorizado, con UI cuidada y evidencia. Profundidad mínima de tarjetas/préstamos y P1 debe acordarse, no inferirse. No sustituir voz/IA/factura por una promesa o formulario sin declarar la limitación.

La contingencia está **aprobada como estrategia**, no como aprobación automática de cada recorte sugerido en SDD-02. El objetivo completo permanece; su activación/detalle requiere decisión humana y trazabilidad.

## Riesgos actualizados

Probabilidad cualitativa, no porcentaje medido. U0 bloquea antes de la acción; U1 primera validación; U2 incremento correspondiente. Se conservan RISK-01 a RISK-11.

| ID | Situación vigente | Probabilidad / impacto / urgencia | Mitigación y condición |
| --- | --- | --- | --- |
| RISK-01 | Stack local no probado; Docker/Finch no disponibles en PATH, Node/CLI sí versionados. | Bloqueo local observado; Alto; U0 | Runtime permitido y autorización POC-01; no afirmar ausencia fuera de PATH ni cambiar a cloud solo. |
| RISK-02 | Objetivo 0/máximo 10 aprobados; cuotas, créditos, precios/permisos y costos reales sin consultar. | Media; Alto; U0 cloud | Preflight/autorización; alertas propuestas no detienen cargos. |
| RISK-03 | Contrato/oráculos documentados; parámetros y transacciones aún sin validar. | Alta sin cierre; Crítico; U0 | Aprobar M-01..08/casos y VF; no inventar fórmulas bancarias. |
| RISK-04 | Confirmación aprobada, sesión/RLS/rutas administrativas sin validar. | Alta sin PoC; Crítico; U0 | POC-02 con rutas directas/privilegiadas; frontera común por canal. |
| RISK-05 | Texto/voz/factura sin corpus/medición/proveedor definitivo. | Alta para error puntual; Alto; U1 | Propuesta editable/confirmada, corpus y umbrales por aprobar. |
| RISK-06 | Gemini API/móvil diferenciados; Alexa/MCP condicionados. | Media-Alta; Medio/Alto si distrae P0; U1 | REST/emisor/scopes primero; timebox propuesto, sin compatibilidad fingida. |
| RISK-07 | Offline financiero diferido y caché privada prohibida; controles no implementados. | Menor superficie por política; Medio residual; U0 SW | POC-05: logout, cambio de usuario, Cache Storage y sin cola financiera. |
| RISK-08 | Protectores/descanso/revisión sin movimientos aprobados; equilibrio pendiente. | Media; Alto; U1/U2 | Reglas/casos de equidad, sin riqueza/volumen o manipulación. |
| RISK-09 | P0+P1 completo más RF-11 con 120–180 h y reserva final. | Alta; Alto; U0 | Hitos, profundidad acordada y contingencia explícita; no reducir por cuenta del agente. |
| RISK-10 | Bloqueo histórico Windows de AWS MCP sin revalidar. | Histórico; Medio; U2 salvo dependencia | CLI como ruta a validar; no eludir políticas. |
| RISK-11 | URL/materiales inexistentes; restore/operación por definir. | Media-Alta; Alto; U1 | Preview autorizada temprana, reserva final, responsable y recuperación. |

| ID | Riesgo añadido de preparación | Estado y tratamiento |
| --- | --- | --- |
| RISK-12 | Publicar diagnósticos/identidad local. | .gitignore y resumen saneado preparados; originales preservados. Revisar candidatos y remoto antes de publicar. |
| RISK-13 | Reintroducción de imágenes/copia o limpieza dependiente del cliente. | Alto antes de POC-04: plazos, barrido y prueba de carga tardía/versiones; no confiar solo en Lifecycle. |
| RISK-14 | Complejidad combinatoria o herramientas bloqueadas por rango. | P0: selector declarativo pequeño, RF-11 y acceso directo a herramientas necesarias. |

## Siguiente paso y parada

Documentación preparada para revisar el preflight de POC-01; ejecución bloqueada por runtime y autorización. DEC-01/02 se resuelven con evidencia, no de antemano. Parámetros monetarios bloquean subcasos que los requieren, no inspección de entorno o transporte exacto simple.

Esperar aprobación humana para la subfase local y habilitar runtime/dependencias. Cloud, despliegues y recursos/inferencias facturables requieren autorización separada después de verificar precio/cuota/permiso. **No se inicia ninguna PoC en SDD-02B.**
