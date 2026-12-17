# Operación, presupuesto y preparación del repositorio

SDD-02B, 2026-12-16. Políticas **CONFIRMED** en DEC-14/15; capacidades cloud, precios efectivos, controles y despliegue **NO VERIFICADOS**. No hay app, manifiestos ni instrucciones de instalación de producto existentes.

## Entorno observado y contexto histórico

| Elemento | Evidencia actual |
| --- | --- |
| Repositorio | D:/Vitacora, rama main; sin commits ni archivos rastreados al iniciar la etapa. |
| Git | Comando de versión: 2.52.0.windows.1. |
| AWS CLI | Comando de versión: 2.43.2; no se consultaron cuenta, permisos o recursos. |
| Node.js | Comando de versión: 24.14.0. |
| npm | Comando local npm.cmd de versión: 11.9.0. |
| Docker/Finch | Ninguno encontrado en PATH de esta sesión. No se comprobó instalación fuera de PATH ni daemon; no se instaló/inició nada. |
| Perfil/región | Contexto confirmado: perfil vitacora, us-east-2; no se publica identidad de cuenta. |
| Toolkit/skill | Instalación y skill aws-amplify v3 históricamente validadas; no se reinstalaron. |
| AWS MCP | Bloqueo de Windows documentado históricamente; no se reintentó conexión ni se eludió la protección. |

Inventario de versiones es **preflight documental**, no ejecución de PoC, prueba de compilación, conexión a PostgreSQL o autenticación AWS vigente. AWS MCP de desarrollo es distinto del servidor MCP candidato del producto; no es requisito automático para usar CLI.

El backend local documentado usa Docker o Finch. Para comenzar la ruta local falta habilitar un runtime permitido, autorizar ejecución/instalación y congelar versiones; no desviar a preview cloud sin elección humana. [AWS: local](https://docs.aws.amazon.com/amplify/latest/userguide/backend-local.html).

## Presupuesto aprobado y autorización

- **Objetivo USD 0; presupuesto máximo USD 10.**
- Desarrollo local prioritario; cuotas gratuitas solo si se verifican en la cuenta/servicio/región.
- Alertas **propuestas** USD 1, 5 y 8, aún no configuradas; no constituyen límites automáticos.
- No activar planes de pago, aprovisionar recursos facturables o ejecutar inferencias facturables sin autorización explícita, aunque la estimación sea menor a USD 10.
- Verificar créditos, cuotas, permisos y precios antes de cada prueba cloud. Costos observados de esta cuenta **no consultados**; no reportar consumo cero por no haberlo leído.
- No asumir un reinicio mensual del máximo. Precisar el período cubierto y la operación durante evaluación al autorizar gasto; mantener una contabilidad acumulada conservadora mientras tanto.
- Revisión humana del consumo y suspensión de nuevas pruebas al acercarse al presupuesto; retrasos de facturación impiden prometer un corte exacto automático.

Amplify Basic tiene cuotas y servicios externos como Bedrock/S3 no se vuelven gratuitos por usarlo. No hay presupuesto aprobado por PoC ni aumento de plan. [Planes y límites](https://docs.aws.amazon.com/amplify/latest/userguide/pricing.html).

## Estimaciones de preparación: escenarios, no cargos ni permisos

Para POC-01/02/05 local con contenedores en el equipo: **USD 0 de consumo AWS por la parte local**, según el modo documentado; no incluye hardware, red o licencias del runtime. Cloud: escenario de USD 0 solo si todas las unidades quedan cubiertas por cuota efectiva verificada; de lo contrario cotizar antes, no asumirlo.

Referencia presupuestaria de IA, **no selección de modelo ni tarifa efectiva verificada de us-east-2**: un ejemplo oficial de AWS para Nova 2 Lite utiliza USD 0.30 por millón de tokens de entrada y USD 2.50 por millón de salida; la tarifa regional/modelo/endpoints debe verificarse al autorizar. Con ese supuesto, 100 consultas de 2000 tokens de entrada y 500 de salida estiman **USD 0.185** de inferencia; 20 páginas con 730 tokens de entrada y 1000 de salida estiman **USD 0.05438**. No incluye reintentos, razonamiento/contexto adicional, hosting, transcripción, S3, limpieza, transferencia o logs. [Ejemplo oficial de costos](https://aws.amazon.com/blogs/machine-learning/pair-nova-2-lite-with-claude-for-cost-optimized-document-processing/).

Esos volúmenes son **propuestas de corpus/lote**, no ejecución autorizada. Si se usa otro modelo o modalidad de imagen, recalcular. No introducir Knowledge Bases, OpenSearch o infraestructura vectorial para esta memoria estructurada.

| PoC | Estimación preliminar | Condición pendiente |
| --- | --- | --- |
| POC-01 | Local USD 0 AWS; preview USD 0 solo dentro de cuota efectiva. | Runtime/versiones, permiso de ejecución y, por separado, recursos/deploy cloud. |
| POC-02 | Local USD 0 AWS; nube incremental según plan/cuotas y volumen. | Identidad/rutas y presupuesto de preview autorizado. |
| POC-05 | Navegación/captura local USD 0 AWS; transcripción no incluida. | Dispositivo, proveedor/región/precio de transcripción y cuota del hosting. |
| POC-03 | Ejemplo de 100 consultas: USD 0.185 de inferencia con los supuestos anteriores. | Modelo/tarifa, contexto, reintentos y tope de lote aprobados. |
| POC-04 | Ejemplo de 20 páginas: USD 0.05438 de inferencia, más almacenamiento/solicitudes/borrado/barrido. | Tamaño/formato, precio S3 y mecanismo de eliminación; sin total fingido. |
| POC-07 | Adaptador sobre app local existente: USD 0 AWS sin inferencias; cliente/proveedor/cloud aparte. | Cliente, OAuth, hosting y precio del asistente. |
| POC-06 | Prueba contra backend ya existente: costo incremental no cuantificable sin dispositivo, endpoint y uso de proveedor. | Cotización antes de ejecutar; no tratar el dispositivo o Alexa como gratuitos. |

Fórmula de presupuesto: unidades de cada servicio × tarifa vigente, más servicios auxiliares, menos créditos/cuotas efectivamente aplicables; estimación separada del real. Falta cerrar totales de POC-04/06; son bloqueos de esas pruebas cloud, no de una lectura o preparación de plataforma local.

## Calidad, disponibilidad y recuperación

Aprobado: GitHub, revisión de cambios y CI/CD; no desplegar con pruebas críticas fallidas. Vitest/Playwright son candidatos, no están instalados. No hay workflows activos ni despliegue automático autorizado.

Monitorear disponibilidad, errores y costos con logs sin datos privados. Respaldos y restauración **comprobables**, no solo exportación generada. Basic no implica PITR disponible: planear exportación/restauración compatible y probar con datos sintéticos. Responsables, frecuencia, retención y RPO/RTO PENDING humano antes de operar una entrega. Imágenes temporales no deben persistir en respaldos permanentes.

Definir URL/recorrido público para jueces con datos sintéticos y acceso privado separado. Mantener disponibilidad durante evaluación; registrar pausas/límites, modo de recuperación y su efecto presupuestario. No crear un monitor que mantenga cómputo despierto sin revisar consumo. [Capacidad y pausas](https://docs.aws.amazon.com/amplify/latest/userguide/backend-capacity.html).

## Repositorio preparado para selección pública, sin publicar

[.gitignore](../.gitignore) excluye diagnósticos privados, originales en .private, secretos/entornos, estado local, logs/dumps y artefactos de dependencias/pruebas. No se excluyen amplify.jsonc, migraciones, lockfiles ni fixtures sintéticos por regla general.

[INFORME-AWS-MCP](../INFORME-AWS-MCP.md) es ahora resumen público saneado. Original preservado byte por byte en **.private/sdd02b-originals/INFORME-AWS-MCP.original.md**, ignorado por Git; los cinco diagnósticos originales permanecen sin alteración y también ignorados. Los informes SDD-01/02 quedan intactos como historia. No se enlaza desde documentación pública a contenido privado requerido para comprender el producto.

Revisar los archivos candidatos con Git y patrones sensibles; no realizar git add/commit ni cambiar visibilidad en SDD-02B. Un remoto configurado no demuestra que sea público, y .gitignore no modifica un remoto ni protege archivos ya publicados. Visibilidad/contenido remoto no consultados.

## Puerta de ejecución

[POC-01](specs/POC-01-amplify.md) define subfase local y cloud por separado. Falta autorización humana para ejecutar la PoC, habilitar/instalar runtime/dependencias y crear/desplegar cualquier recurso. El contrato monetario detallado bloquea las pruebas financieras que dependan de él, no la verificación mínima del entorno. No se inicia la siguiente etapa por finalizar esta documentación.
