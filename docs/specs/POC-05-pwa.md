# POC-05 — PWA, sesiones y privacidad online

SDD-02B. Orden **3**. **No ejecutada / no autorizada**. Requisitos RF-06.02/03, RF-11, RNF-01/02/04. DEC-12 política online CONFIRMED; registro financiero offline DEFERRED.

## Hipótesis, versiones y dependencias

Una PWA Next.js puede instalarse, capturar cámara/micrófono y mantener sesión sin cachear finanzas privadas ni permitir operaciones offline. Base exacta del fixture/SDK en [POC_PROTOCOL](POC_PROTOCOL.md), POC-01 y sesión POC-02. Navegador/OS/dispositivo exactos PENDING de inventario y selección antes de ejecutar; no declarar soporte universal.

Matriz propuesta: un escritorio Windows y dos dispositivos/navegadores móviles representativos disponibles, sujeto a aprobación. Si falta uno, documentar cobertura pendiente en lugar de marcarla probada. Transcripción es una dependencia distinta de capturar audio; proveedor/región/costo todavía por elegir.

## Procedimiento reproducible futuro

1. Congelar matriz/versiones y origen seguro, manifest/instalación, política de caché solo pública y estados sin conexión.
2. Instalar/abrir la PWA en cada combinación soportada; probar actualización del service worker y cambio de versión sin arrastrar datos privados.
3. Con datos sintéticos, aceptar/denegar/ignorar/revocar permisos de cámara y micrófono; capturar archivo/voz y comprobar alternativa manual accesible.
4. Probar sesión A, logout, sesión B, expiración, atrás y recarga; inspeccionar Cache Storage/almacenamiento/red sin copiar tokens a evidencia.
5. Desconectar antes de registro y durante solicitud; mostrar pantalla/error comprensible y no anunciar éxito no confirmado. Reconectar sin enviar escrituras en cola.
6. Comparar captura + transcripción candidata con corpus sintético solo tras aprobación de proveedor/gasto; distinguir captura correcta de texto reconocido y registrar acentos/formatos.
7. Verificar configuración/descanso de notificaciones en el canal que se acuerde; no declarar push funcional si no se probó.

## Datos sintéticos y criterios medibles

Diez recorridos de sesión/captura por combinación como propuesta de cobertura; audio/imagen ficticios sin finanzas reales. Los objetivos UX de [PRODUCT_VISION](../PRODUCT_VISION.md) son por validar, no límites ya cumplidos.

| ID | Criterio de salida |
| --- | --- |
| CA-POC-05-01 | Instalación/apertura y actualización documentadas en cada combinación acordada; indicar las incompatibles sin generalizar. |
| CA-POC-05-02 | Permisos concedidos permiten captura; denegados/ignorados/revocados no bloquean la salida o alternativa accesible. Archivos y formato identificados. |
| CA-POC-05-03 | Tabla de alternativas de transcripción español con proveedor/versión/región/costo y resultados por caso si se autoriza inferencia; no llamar transcripción a la sola grabación. |
| CA-POC-05-04 | Cero respuestas/archivos financieros privados en caché SW del conjunto probado y cero exposición de A al cambiar a B o navegar atrás. |
| CA-POC-05-05 | Offline informa y rechaza operaciones; cero movimientos encolados o duplicados al reconectar, con resultado consistente ante respuesta de red incierta. |
| CA-POC-05-06 | Notificaciones/descanso y revocación cumplen configuración aprobada en el canal probado; si falta canal, queda bloqueado, no aprobado. |

## Evidencia, riesgos, costos, limpieza y alternativa

Matriz con versiones, pasos por caso, capturas sintéticas, inspección de caché saneada y trazas de sesión/red sin tokens. Riesgos RISK-05/07/14; no evaluar datos reales.

Estimación: captura/navegación local USD 0 AWS; preview solo con cuotas/plan efectivos. Transcripción/push no incluidos: calcular unidades/minutos/solicitudes y tarifa antes de ejecutarlos; presupuesto de prueba no asignado. [OPERATIONS](../OPERATIONS.md).

Limpiar instalación/cachés/archivos sintéticos del dispositivo con autorización, sin borrar perfiles personales; retirar permisos de prueba. Si no funciona una combinación, usar web/carga de archivo como contingencia de acceso y proponer alternativa de transcripción compatible; no retirar voz o instalación del alcance sin aprobación. Nunca habilitar caché financiera offline como workaround.
