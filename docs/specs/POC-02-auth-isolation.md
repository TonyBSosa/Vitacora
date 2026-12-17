# POC-02 — Identidad, aislamiento y arquitectura transaccional

SDD-02B. Orden **2**. **No ejecutada / no autorizada**. DEC-01/02 siguen pendientes. Requisitos RF-01, RF-03, RF-05.08, RNF-02/03/04; RISK-03/04.

## Hipótesis, versiones y dependencias

Better Auth administrado, Data API y la frontera financiera candidata pueden conservar identidad/aislamiento y ejecutar comandos compuestos exactos. Base de versiones/digest/SDK de [POC_PROTOCOL](POC_PROTOCOL.md) y fixture L de POC-01; SQL/RPC y método de sesión son alternativas, no decisiones finales. No desplegar una segunda instancia de auth por defecto.

La subfase cloud requiere autorización propia. La garantía financiera se especifica en [DATA_MODEL](../DATA_MODEL.md); aprobar sus parámetros/casos que afecten la prueba antes de medirlos. No hacen falta Cuchumbos o monetización para verificar una transferencia sintética.

## Procedimiento reproducible futuro

1. Congelar identidad de conexión y arquitectura de cada ruta: usuario con token, anónimo, servidor con sesión y acceso SQL/administrativo. Documentar cuáles omiten RLS.
2. Crear usuarios sintéticos A/B y datos propios/relacionados; registrar autorizaciones/grants/políticas. La identidad proviene de autenticación validada, no de owner_id enviado por cliente.
3. Verificar login/logout, expiración, recuperación mediante correo de prueba y SSR sin filtrado por caché. Probar token inválido/revocado.
4. Ejecutar matriz dueño/ajeno/anónimo por leer/crear/editar/borrar y por cada ruta expuesta, incluidas llamadas directas a Data API, vistas/RPC y caminos privilegiados.
5. Intentar propietario falso, referencia a cuenta ajena y cambio de propiedad. Probar acceso propio como control positivo para no confundir cero filas por política incompleta con aislamiento correcto.
6. Ejecutar **VF-01 a VF-06** con oráculos aprobados y fallos/reintentos/concurrencia controlados; comparar opción servidor/RPC sin crear dos motores financieros.
7. Repetir casos críticos en preview solo si se autoriza; documentar diferencias local/nube y cualquier ruta privilegiada no demostrada.
8. Revisar evidencia, costos y propuesta de DEC-01/02; no considerar cierre técnico por login positivo.

## Datos sintéticos y criterios medibles

Dos usuarios ficticios, sesiones separadas, cuentas HNL/USD, tarjeta sin fórmulas bancarias y operaciones O-01 a O-15 de [TESTING](../TESTING.md). Usar solo casos cuyas reglas estén aprobadas; registrar bloqueados por redondeo/imputación en vez de inventar resultados.

| ID | Criterio de salida |
| --- | --- |
| CA-POC-02-01 | Registro/login/logout/expiración/recuperación probados para el método elegido y sin reutilizar sesión de otro; evidencia SSR y navegación atrás/caché. |
| CA-POC-02-02 | Cero lecturas/mutaciones cruzadas en la matriz A/B/anónimo; 100% de controles positivos propios correctos en las rutas probadas. |
| CA-POC-02-03 | Todas las rutas elegidas, incluidas directas/privilegiadas, impiden bypass de autorización/confirmación y referencias ajenas; no depende del filtro UI. |
| CA-POC-02-04 | RLS/grants probados con usuarios reales de prueba, no mediante SQL administrador; documentar y comprobar autorización explícita donde RLS se omite. |
| CA-POC-02-05 | Costo y limitaciones local/nube registrados; recuperar/borrar usuarios sintéticos conforme al alcance de prueba, sin secretos en evidencia. |
| CA-POC-02-06 | VF-02/03: transferencia atómica, compra/pago sin doble gasto y cargos separados, contra oráculos aprobados, sin discrepancias. |
| CA-POC-02-07 | VF-04/05: propuesta de 10 reenvíos concurrentes de un mismo comando produce una operación; contenido distinto con misma clave no cambia el resultado; dos operaciones legítimas iguales permanecen dos. Probar respuesta perdida y versión obsoleta. |
| CA-POC-02-08 | VF-06: conciliación/corrección trazables y consulta de previsto/escenario sin escritura contable; VF-01 sigue exacto entre transporte y dominio. |

Conteo de reenvíos es parámetro de prueba propuesto; privacidad/atomicidad no admiten fallos conocidos para aprobar. Una lista vacía puede ser denegación correcta si tampoco filtra metadatos ni muta; no se exige un único código HTTP.

## Evidencia, riesgos, costos, limpieza y contingencia

Entregar mapa de rutas/roles, matriz completa esperado/observado, oráculos y versiones, eventos de fallo/commit/reintento sin datos privados y diferencias local/nube. Proponer arquitectura, no declararla definitiva sin revisión.

Riesgos: conexiones administrativas omiten RLS; grants directos pueden saltar reglas; correcciones/concurrencia y rollback mal evaluados. Costos: local USD 0 AWS; nube incremental por plan/cuotas autorizados, no cuantificado sin recursos/volumen. Referencia [OPERATIONS](../OPERATIONS.md).

Limpiar únicamente cuentas/filas sintéticas creadas y autorizadas; no resetear base o borrar app preexistente. Guardar evidencia saneada y detener local. Si falla aislamiento o transacción, detener nuevos canales, revisar grants/frontera y repetir solo tras corrección autorizada; no resolver desactivando RLS o agregando permisos amplios.
