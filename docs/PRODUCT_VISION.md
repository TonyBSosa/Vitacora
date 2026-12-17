# Visión de producto

Estado: **CONFIRMED** para propósito, público, principios y prioridad estratégica. Fuentes: SDD-01 y consolidación humana SDD-02B. Funcionalidades aún no implementadas; alcance en [REQUIREMENTS](REQUIREMENTS.md).

## Propósito y problema

Vitácora busca transformar el seguimiento de las finanzas personales en un hábito sostenible mediante inteligencia artificial, gamificación y comunidad. El problema central es la dificultad de registrar y revisar las finanzas con constancia, incluso cuando existen herramientas para hacerlo.

La aplicación debe ayudar a comprender la situación personal y actuar con información, reduciendo la fricción de registrar movimientos y conectando la revisión cotidiana con metas propias.

## Público objetivo

Jóvenes y adultos con responsabilidades financieras reales que desean mejorar sus hábitos, independientemente de sus ingresos o situación económica. No se han definido todavía segmentos de investigación, muestra de usuarios ni métricas base; no existen resultados de validación de usuarios en el repositorio.

## Propuesta de valor

- Gestión financiera y proyecciones comprensibles, basadas en cálculos precisos.
- Registro con mínima fricción mediante los canales aprobados en el catálogo de requisitos.
- Asistente contextual que explica y propone, con autorización revocable y confirmación para modificar movimientos.
- Progresión personal y comunidad que motivan hábitos sostenidos sin comparar riqueza.
- Experiencia cálida, accesible y mobile-first, con datos financieros privados protegidos.
- Acompañamiento financiero progresivo P0: configuración y dashboard adaptativos, misiones pequeñas reutilizables y presentación gradual según objetivos, conocimiento y situación; acceso directo a herramientas necesarias sin esperar semanas.

Son intenciones de producto, no beneficios medidos ni capacidades disponibles.

## Principios no negociables

- Reconocer constancia, organización, conocimiento y progreso respecto a la propia situación.
- No premiar riqueza, ingresos elevados, montos absolutos ni cantidad de transacciones.
- No penalizar gastos necesarios o emergencias ni promover recortes indiscriminados.
- Separar rango activo de historia de progreso; preservar logros y accesorios conforme a RF-07.
- No utilizar mecanismos pay-to-win.
- Evitar mecánicas manipulativas; reconocer revisiones significativas aunque no haya movimientos. Separar nivel de acompañamiento, rango profesional y permisos.
- No publicar automáticamente información financiera privada en perfiles o competencias.
- Mantener precisión y trazabilidad; la IA no es fuente de verdad de los saldos.

## Prioridad estratégica y límites

La prioridad inmediata es una entrega competitiva para AWS Amplify Your Ideas Competition, categoría Daily Life Enhancement. Calidad, innovación, experiencia de usuario, precisión financiera y velocidad de desarrollo tienen prioridad sobre la rentabilidad comercial futura.

La entrega busca **P0 + P1 completo**, con dedicación disponible de **4–6 horas diarias** y un mínimo competitivo como contingencia, nunca como reducción silenciosa. P1 se programa sin comprometer estabilidad de P0. Cuchumbos, comparación colectiva de precios y monetización quedan después del hackathon.

No habrá publicidad, suscripciones, cobros ni pagos reales durante el hackathon. Freemium, suscripción sin anuncios, personalizaciones premium y anuncios voluntarios no intrusivos son posibilidades P2; nunca usar datos financieros para segmentación publicitaria. Recompensas futuras deben respetar la prohibición de pay-to-win.

Vitácora no custodiará ni transferirá dinero, incluyendo metas comunitarias y Cuchumbos. Una interpretación de comprobante con IA no equivale a validación bancaria. La futura integración de pagos necesita una decisión explícita de alcance; no autoriza cambiar ese límite.

## Validación futura

Objetivos UX preliminares de SDD-02B: registro de gasto **5–15 s**, revisión diaria **aproximadamente 1 min**, misión **1–3 min** y revisión semanal **aproximadamente 5 min**. Son objetivos **PROVISIONAL** por validar, no resultados ni condiciones que autoricen omitir confirmación o accesibilidad. Instrumentación, muestra y umbrales definitivos siguen PENDING.

La [especificación RF-11](specs/SPEC-RF11-progressive-guidance.md) desarrolla los flujos y criterios de acompañamiento. La IA puede recomendar el siguiente paso y adaptar explicaciones; no controla permisos, cálculos o reglas de progresión. Al cerrar una etapa se pregunta si continuar o terminar por hoy, conservando el progreso.

Experiencia y marca: [DESIGN_SYSTEM](DESIGN_SYSTEM.md). Prioridades y dependencias: [ROADMAP](ROADMAP.md). Obligaciones de entrega: [HACKATHON](HACKATHON.md).
