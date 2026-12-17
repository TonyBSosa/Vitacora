# Identidad visual y experiencia progresiva

SDD-02B: marca/paleta, responsive, dashboard adaptativo, moderación de animaciones y **objetivo WCAG 2.2 AA CONFIRMED**. Tipografía, navegación y mockups son propuestas/pendientes. No hay UI ni activos de producto implementados.

## Marca y paleta

**Vitácora**. Concepto de logotipo: V integrada con checkmark, sin archivo final producido.

| Token | Color |
| --- | --- |
| Ink | #181236 |
| Violet | #512BD4 |
| Pink | #FF4B72 |
| Yellow | #FFB800 |
| Cyan | #4CC9F0 |

La asignación semántica se valida por contraste; no todas las combinaciones son accesibles por pertenecer a la paleta.

## Dirección y accesibilidad

Experiencia premium, cálida, sencilla y progresiva; mobile-first y responsive. Apple y Headspace son referencias de calidad, sin permiso para copiar marcas o personajes. Lenguaje natural, concreto y cercano, sin clichés motivacionales ni presión para gastar/registrar más.

Objetivo aprobado: [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/). Falta demostrarlo en mockups y producto con contraste, foco/teclado, etiquetas, mensajes, gráficos comprensibles y flujos completos; no se declara conformidad por usar una biblioteca. Animaciones moderadas y respeto a reduced motion. **Plus Jakarta Sans es candidata**, no tipografía definitiva; derechos de uso, fuentes y carga deben verificarse antes de incorporar activos.

Avatar original personalizable con estética 3D clay; técnica y arte pendientes. Una imagen prerenderizada o composición por capas es propuesta para reducir complejidad; no se ha aprobado un motor 3D ni una biblioteca adicional. No usar recursos de terceros sin derechos suficientes.

## Dashboard y acompañamiento P0

El dashboard presenta situación y siguiente paso según objetivos, conocimientos y cambios financieros, sin ocultar herramientas necesarias por rango o tiempo de progresión. Separar nivel de acompañamiento de rango profesional y permisos. Al cerrar etapa, ofrecer continuar o terminar por hoy y conservar progreso.

Diseñar misiones pequeñas reutilizables y estados de inicio/reanudación; no un árbol de cientos de combinaciones hardcodeadas. Las sugerencias de IA deben ser identificables, editables y confirmables sin llenar formularios con hechos inventados. Especificación: [RF-11](specs/SPEC-RF11-progressive-guidance.md).

## Flujos y estados a representar en mockups

- Onboarding adaptativo: omitir, guardar, reanudar, continuar/terminar.
- Registro manual/texto/voz/factura: campos observados frente a sugeridos, ambigüedad relevante, propuesta versionada y confirmación.
- Real/previsto/flotante/escenario y tasa manual/automática claramente diferenciados.
- Error de red, sesión vencida, consentimiento revocado, permiso de cámara/micrófono denegado y carga temporal vencida.
- Offline informativo, sin sugerir que se guardó una operación financiera.
- Racha protegida/descanso, rango activo e historia; privacidad social privada por defecto.

## Objetivos por validar y pendientes

Objetivos UX preliminares y fuente única de sus tiempos: [PRODUCT_VISION](PRODUCT_VISION.md). Medir con datos sintéticos y usuarios de prueba, incluyendo confirmaciones y accesibilidad; no prometer tiempos alcanzados.

DEC-11: aprobar tipografía, mockups, navegación, escala/semántica, breakpoints, componentes y arte. DEC-09: equilibrio de rangos/XP/protectores; no mostrar números como definitivos. DEC-16: validar métricas de experiencia. El diseño comienza con plataforma/onboarding y continúa durante desarrollo; no se reserva solo al final.
