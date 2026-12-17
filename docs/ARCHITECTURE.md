# Arquitectura provisional y validación técnica

SDD-02B: **DEC-01 y DEC-02 PENDING de PoC**. Stack candidato recibido en SDD-01, no definitivo ni implementado. Preferencias monetarias, límites de IA y políticas de seguridad aprobadas no demuestran compatibilidad del stack. Historial: [ADR-0001](decisions/ADR-0001-provisional-architecture.md), [auditoría SDD-02](SDD02_AUDIT.md).

## Principios confirmados

Simplicidad, velocidad, dominios/funcionalidades y separación de presentación, negocio y persistencia; evitar microservicios innecesarios. Un motor financiero determinista compartido por manual, texto, voz, factura y API externa. Transacciones/restricciones, idempotencia, concurrencia y trazabilidad. Autorización en servidor y aislamiento de usuarios en todas las rutas; integraciones IA desacopladas.

Acompañamiento P0 mediante reglas declarativas y prioridades, separado de rango/permisos. La IA recomienda, no controla cálculos o progresión. Memoria selectiva estructurada sin vectorización innecesaria. Conexión obligatoria para operaciones financieras y archivos temporales según [SECURITY](SECURITY.md).

## Stack candidato y estado

| Capa | Candidato / preferencia | Validación pendiente |
| --- | --- | --- |
| Web | Next.js, TypeScript | Versión/parche/adaptador, compilación, SSR, sesiones y caché; POC-01/02. |
| UI | Tailwind CSS, shadcn/ui, Motion, Recharts | Compatibilidad, licencias, accesibilidad y carga; no son condición para probar una suma exacta. |
| Plataforma | AWS Amplify Gen 3, plan gratuito verificado | Permisos, límites, costos, región y despliegue; POC-01 cloud requiere autorización separada. |
| Identidad | Better Auth administrado | Método de acceso, recuperación, sesión SSR y aislamiento; POC-02. No instalar otro auth por defecto. |
| Datos | PostgreSQL administrado; NUMERIC y API con cadenas decimales como preferencia | Transporte exacto, escalas/redondeo y frontera transaccional; VF-01 a VF-06. |
| Entradas | Data API, Next.js API/REST | Un único camino de comandos sin bypass por rutas alternativas; DEC-01/02. |
| IA | Amazon Bedrock candidato | Modelo/región, salida estructurada, permisos, calidad y costo; POC-03/04. |
| Archivos | Amazon S3 candidato para temporales privados | Borrado ante confirmación/cancelación/vencimiento y copias/versiones; POC-04. |
| Canales | API autenticada P0; MCP posible; Alexa condicional | Scopes/emisor/confirmación y cliente real; POC-07/06. Gemini API no equivale al asistente móvil. |
| Cliente | Responsive/PWA | Manifest, instalación, cámara/micrófono, sesión y pantalla offline sin datos privados; POC-05. |
| Local | Docker o Finch | Ninguno disponible en PATH al inventariar; no se comprobó instalación fuera de PATH ni daemon. |
| Calidad | Vitest y Playwright candidatos; GitHub Actions | Versiones/checks y política de despliegue; no hay dependencias ni workflows instalados. |

La skill aws-amplify v3 y Amplify Gen 3 son conceptos distintos. La documentación oficial describe Next.js desde 15.5.15 y recomienda 16.2+, con runtime de servidor Node.js 24; se propone evaluar **Next.js 16.2 o posterior compatible**, fijando parche y adaptador antes de ejecutar. Esto no afirma que exista paquete instalado. [Compatibilidad SSR](https://docs.aws.amazon.com/amplify/latest/userguide/ssr-supported-features.html).

## Frontera financiera por evaluar

**Alternativa preferida de investigación, todavía PROVISIONAL:** módulo financiero centralizado en servidor Next.js y una transacción SQL corta por comando compuesto, con identidad/propiedad verificadas y sin concesiones de escritura directa que permitan saltarlo. Alternativa: comandos RPC con privilegios cuidadosamente diseñados. Comparar en POC-01/02; no seleccionar ambas como dos motores distintos.

Las conexiones SQL administrativas y llamadas con credenciales AWS pueden omitir RLS. Si se elige ese camino, el servidor debe verificar propiedad de todas las entidades con identidad validada, y probar casos negativos. Una política RLS sobre la Data API no demuestra protección de SQL administrativo. [AWS: conexiones](https://docs.aws.amazon.com/amplify/latest/userguide/backend-database-connect.html).

Para tablas privadas expuestas por Data API, grants y políticas RLS explícitos y prueba como dueño, usuario ajeno y anónimo. No deshabilitar RLS ni convertir ser autenticado en permiso sobre cualquier usuario. [AWS: RLS](https://docs.aws.amazon.com/amplify/latest/userguide/backend-rls.html).

Propuestas/confirmaciones de IA son inmutables, versionadas y de uso único; su consumo debe coordinarse con el commit para evitar reenvíos o cambios distintos de lo confirmado. No mantener transacciones mientras se espera IA, archivo o decisión del usuario. Varias llamadas HTTP no constituyen una transacción conjunta.

## Acompañamiento, proactividad y memoria

Selector declarativo pequeño para misiones/dashboard; criterios y versiones del catálogo por aprobar. Memoria estructurada editable/eliminable, con datos mínimos por petición. Propuesta de IA no otorga permisos ni XP.

Recurrencias pueden ser automáticas o manuales según configuración individual. Proactividad/avisos y vencimiento de imágenes necesitan mecanismo de ejecución confiable; no asumir cron gratuito en el backend ni reemplazar notificación preventiva por polling sin decisión. Evaluar complejidad/costos antes de añadir Scheduler o funciones externas. [Lógica de servidor](https://docs.aws.amazon.com/amplify/latest/userguide/backend-server-logic.html).

## Orden y puertas

1. POC-01: versiones, runtime, entorno local, persistencia y transporte exacto VF-01; cloud es subfase separada.
2. POC-02: autenticación, aislamiento y arquitectura transaccional; completar VF-02 a VF-06.
3. POC-05: PWA, sesión y privacidad con operación online.
4. POC-03: texto/IA, propuestas y memoria/consentimiento.
5. POC-04: extracción y eliminación segura de imágenes.
6. POC-07: API/asistentes y MCP si aporta; POC-06: Alexa al final, condicionada a viabilidad.

[Planes](specs/README.md). Solo después de evidencia y revisión humana se decide arquitectura definitiva. Ninguna PoC se ejecuta en SDD-02B. Fórmulas/parámetros: [DATA_MODEL](DATA_MODEL.md); permisos, borrado y privacidad: [SECURITY](SECURITY.md); presupuesto/autorizaciones: [OPERATIONS](OPERATIONS.md).
