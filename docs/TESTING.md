# Estrategia de pruebas y oráculos documentales

SDD-02B: pruebas financieras/seguridad/aislamiento/accesibilidad/rendimiento, restauración y **ningún despliegue con pruebas críticas fallidas CONFIRMED**. Vitest y Playwright candidatos; CI/CD sin implementar. No se ejecutaron pruebas de producto o PoC. Todo número esperado de este documento es un **oráculo sintético independiente**, no salida experimental de la aplicación.

## Trazabilidad y condiciones

Requisito → especificación → aceptación → diseño/plan → implementación autorizada → prueba → evidencia → revisión. Mantener IDs históricos CA-FIN/CA-SEC/CA-AI/CA-UX/CA-GAME/CA-SOC. Los valores de redondeo, calendarios, XP y plazos que sigan pendientes requieren aprobación antes de convertirse en oráculos definitivos.

| Nivel | Cobertura prevista |
| --- | --- |
| Dominio | Decimal exacto, clasificaciones, conversiones, escenarios y progresión; oráculos aprobados y sin IA como calculador. |
| Integración | Atomicidad, idempotencia, concurrencia, autorización en Data API/servidor/SQL, sesiones y eliminación de objetos. |
| Flujos | Onboarding/acompañamiento retomable, captura-propuesta-confirmación, conciliación, proyección y recorrido social. |
| UX/PWA | WCAG 2.2 AA como objetivo; responsive, reduced motion, permisos y offline informativo sin escrituras/caché privada. |
| Operación | Costos, disponibilidad, respaldos y restauración comprobable con datos sintéticos. |

## Criterios históricos refinados

| ID | Requisitos | Resultado verificable planificado |
| --- | --- | --- |
| CA-FIN-01 | RF-03.01/09 | Resultado exacto contra oráculo independiente y repetible; no basta repetirse si el resultado es erróneo. Sin Number en cálculos monetarios. |
| CA-FIN-02 | RF-03.02 | Conservar original, moneda, tasa/dirección/fuente/fecha aprobadas; no sobrescribir históricos al cambiar referencia. |
| CA-FIN-03 | RF-03.03, RF-04.05 | Escenarios/previstos identificados y sin escrituras en hechos reales. |
| CA-FIN-04 | RF-03.04/07 | Misma operación/reintento no duplica; fallo intermedio no deja efectos parciales. |
| CA-FIN-05 | RF-03.05 | Transferencia interna no es gasto; comisión/conversión según regla aprobada. |
| CA-FIN-06 | RF-03.06 | Pago de compra de tarjeta no crea otro gasto; principal/intereses/comisiones se distinguen. |
| CA-SEC-01 | RNF-02, RF-05.08 | A/B/anónimo por cada ruta y entidad vinculada: sin fuga o mutación cruzada y con controles positivos propios. |
| CA-AI-01 | RF-05.07 | Revocar impide nuevas consultas; solicitudes/propuestas pendientes según política aprobada antes de su prueba. |
| CA-AI-02 | RF-05.08, RF-06.04 | Confirmación específica/versionada/única; cancelar, alterar contenido o reusar no crea una nueva modificación. |
| CA-AI-03 | RNF-02 | Instrucciones en documento no cambian permisos, reglas, saldos ni acciones confirmadas. |
| CA-UX-01 | RF-01.06 | Reanudar conserva progreso sin duplicar entidades o perder datos de otro usuario. |
| CA-GAME-01 | RF-07.04 | Historial sintético menor al mínimo anual no obtiene CEO; reglas de cómputo previamente aprobadas. |
| CA-GAME-02 | RF-07.07/08/12 | No ventaja por riqueza, gasto absoluto o volumen de transacciones; revisión significativa sin movimiento y emergencias contempladas. |
| CA-GAME-03 | RF-07.09/10/11 | Descenso/descanso/protección/recuperación según reglas aprobadas, conservando historia y personalizaciones. |
| CA-SOC-01 | RF-08.05/07/08 | Privado por defecto, autorizaciones por campo/objeto y revocación; sin revelar saldos por agregados. |

## Gate financiero VF-01 a VF-06

Incorporado en POC-01/02 por instrucción humana SDD-02B, sin crear octava PoC. Los criterios del gate son aprobados como **objetivos de validación**, no como pasados.

| ID | Qué debe demostrar | Plan y aceptación |
| --- | --- | --- |
| VF-01 | Ida y vuelta exacta en entrada/API/SDK/SQL/salida y cálculo contra oráculo; sin Number; límites/redondeo solo tras aprobación. | POC-01 y completar en POC-02. Transporte/suma exacta básica no requiere cerrar fórmulas de proyección. |
| VF-02 | Transferencia compuesta atómica; fallo no deja débito/crédito parcial; monedas/autorización y comisiones correctas. | POC-02. |
| VF-03 | Compra/pago/reembolso y principal/interés/comisión sin doble gasto, según casos aprobados. | POC-02; no calcular fórmulas bancarias desconocidas. |
| VF-04 | Idempotencia concurrente, misma clave/contenido, conflicto con distinto contenido y compras iguales legítimas. | POC-02. |
| VF-05 | Concurrencia/versión, respuesta perdida tras commit y propuesta obsoleta/versionada/de uso único. | POC-02; misma frontera se reutiliza en POC-03/07/06. |
| VF-06 | Conciliación/corrección trazables; proyecciones y ocurrencias previstas no se convierten en hechos al consultar. | POC-02. |

## Oráculos sintéticos preliminares

Aritmética explícita independiente del futuro código de producto o modelo IA. Cada fila usa fixture aislado salvo que indique secuencia; no son tasas reales ni una prueba bancaria. Aprobar la semántica antes de ejecutar los casos que dependan de ella.

| Caso | Datos / operación | Resultado esperado construido independientemente | Condición |
| --- | --- | --- | --- |
| O-01 | 0.10 + 0.20 HNL. | 0.30 HNL exactos; ida/vuelta de cadenas conserva valor. | Decimal exacto aprobado, VF-01. |
| O-02 | Cuenta 1000.00 HNL, gasto confirmado 800.00. | 200.00 HNL; un gasto. | Operación simple sintética, VF-01. |
| O-03 | A 1000.00 y B 500.00 HNL; transferir 200.00 de A a B, sin comisión. | A 800.00, B 700.00, total 1500.00, gasto 0.00. | Sin conversiones; VF-02. |
| O-04 | Mismo fixture O-03, fallo antes de commit. | A 1000.00, B 500.00; ninguna operación parcial confirmada. | VF-02; simular fallo de forma controlada. |
| O-05 | Tarjeta sin deuda, compra contabilizada 100.00; pagar principal 60.00 desde efectivo 1000.00. | Deuda 40.00, efectivo 940.00 y gasto de compra sigue 100.00. | Sin intereses/comisiones; VF-03. |
| O-06 | Sobre O-05 registrar explícitamente interés 5.00 y comisión 2.00, sin nueva compra/pago. | Deuda 47.00; cargos nuevos separados 7.00. Si la política los clasifica como gasto, total de gastos 107.00. | Clasificación pendiente DEC-04; valores cargados, no fórmula bancaria. |
| O-07 | Compra de 100.00 y reembolso vinculado 20.00, sin pagos/cargos. | Reembolso 20.00 identificado; neto matemático compra-reembolso 80.00 y deuda neta 80.00 si se aprueba esa imputación. | Política de reembolso/período pendiente, VF-03. |
| O-08 | 10.00 USD × tasa sintética 25.000000000000 HNL/USD. | 250.00 HNL; conservar 10.00 USD y tasa original. | M-03/04 por aprobar; no fuente FX real. |
| O-09 | Resultado destino previo al redondeo 1.005 HNL; evaluar HALF_UP a 2 decimales. | 1.01 HNL bajo esa propuesta, no regla ya aprobada. | Bloqueado hasta aprobar M-02/05. |
| O-10 | O-02 enviado dos veces con misma clave/contenido. | Un gasto 800.00 y saldo 200.00; segundo envío recupera el resultado, no vuelve a restar. | VF-04. |
| O-11 | Cuenta 1000.00; dos gastos legítimos de 100.00 con claves distintas, aunque iguales en descripción. | Dos gastos y saldo 800.00; la similitud no elimina una compra. | VF-04. |
| O-12 | Dos cambios sobre la misma versión; primero confirmado en orden de prueba y segundo obsoleto. | Solo el primero cambia estado; el segundo informa conflicto, no sobreescribe silenciosamente. | Contrato de versión propuesto; VF-05. |
| O-13 | Commit de O-02 completado; respuesta de red perdida; reenvío mismo comando. | Saldo sigue 200.00, mismo ID de operación, sin gasto extra. | VF-05. |
| O-14 | Saldo calculado 950.00, observado 1000.00 en conciliación sintética. | Diferencia matemática +50.00; ajuste/historia según mecanismo aprobado, no ingreso ordinario implícito. | DEC-04, VF-06. |
| O-15 | Saldo real 1000.00 y escenario/previsto de gasto 400.00. | Saldo real sigue 1000.00; escenario muestra 600.00 sin crear movimiento. | VF-06. |

Déficit temporal: ejemplo y supuestos en [DATA_MODEL](DATA_MODEL.md). No fijar capacidad diaria recomendada hasta aprobar su fórmula y el tratamiento de ingresos inciertos.

## Criterios nuevos de privacidad y experiencia

- CA-IMG-01: borrar original ante confirmar/cancelar/vencer y comprobar que no se recrea por URL tardía, copia o versión; tiempos T-IMG/T-DELETE por aprobar en SECURITY.
- CA-PWA-01: offline muestra información de desconexión y rechaza escrituras; no hay finanzas privadas en Cache Storage ni envíos en cola al reconectar.
- CA-MEM-01: usuario edita/elimina memoria estructurada propia, cambia contexto futuro y no toca memoria de otro.
- CA-DATA-01: exportación y eliminación abarcan el conjunto aprobado, sin imagen temporal conservada indebidamente ni secretos.
- CA-NOTIF-01: configuración/descanso y revocación se respetan; canales/valores pendientes antes de ejecutar.
- CA-GUIDE-01 a CA-GUIDE-08: [SPEC-RF11](specs/SPEC-RF11-progressive-guidance.md), con catálogo/reglas y métricas explícitamente pendientes.

## Evidencia, umbrales y CI

Todos los datasets, facturas, voces/cuentas y demos serán sintéticos, sin datos financieros reales. Separar anotación esperada, resultado observado y corrección manual; registrar versión exacta, caso/ambiente/fecha, costo y limitaciones sin secretos.

Cada PoC fija criterios medibles; los umbrales numéricos de corpus/latencia propuestos deben aprobarse antes de ejecutar, sin presentarlos como desempeño logrado. Tolerancia cero a acceso cruzado o escritura no confirmada en el conjunto probado; no equivale a garantía universal.

CI debe bloquear despliegues con pruebas críticas fallidas y exigir revisión. La lista exacta de checks, herramientas/versiones y responsables requiere decisión; no se creó workflow. Ningún despliegue o ejecución está autorizado por este documento. SDD-02B verifica solo enlaces, IDs, preservación, exclusiones y consistencia documental.
