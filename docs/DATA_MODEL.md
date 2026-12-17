# Modelo conceptual y contrato financiero preliminar

Actualización SDD-02B, 2026-12-16. Requisitos de producto **CONFIRMED** en DEC-03/04/05; representación técnica preferida **PROVISIONAL**; parámetros y fórmulas marcados abajo requieren **aprobación humana**. Esquema físico y transacciones requieren **POC-01/02**. No hay SQL, migraciones ni implementación.

## 1. Contrato monetario aprobado

- Multimoneda inicial **HNL y USD**, extensible; moneda principal configurable por usuario.
- Tipo de cambio híbrido: referencia automática cuando exista fuente confiable y posibilidad de modificación manual. La fuente automática **no es dependencia obligatoria del MVP**.
- Conservar importes/monedas originales y tasas históricas aplicadas, sin reescribir hechos al cambiar preferencias o referencias.
- Aritmética decimal exacta; prohibido JavaScript **Number** para cálculos monetarios. Preferencia técnica: PostgreSQL **NUMERIC** y cadenas decimales en API, pendiente de validar transporte, SDK y dominio.
- Separar previstos, propuestas y escenarios de hechos contabilizados; motor determinista único para todos los canales.
- Atomicidad, idempotencia, integridad, concurrencia y correcciones trazables. La IA nunca es fuente de verdad de los saldos.

## 2. Parámetros propuestos, no aprobados como política definitiva

Estos valores concretan una propuesta revisable; no se convertirán en resultados de PoC ni reglas bancarias por estar escritos. DEC-03/04 deben aprobarlos antes de usarlos en el núcleo financiero.

| Parámetro | Propuesta técnica/preliminar | Estado y condición |
| --- | --- | --- |
| M-01 Representación | API: cadena decimal canónica con punto, sin separadores de miles ni notación exponencial. Importe y moneda siempre juntos. Cálculo exacto en servidor. | PROVISIONAL; comprobar ida/vuelta del SDK/SQL en VF-01. |
| M-02 Precisión de importes | Para el conjunto inicial HNL/USD, evaluar NUMERIC(20,2), con un máximo de 18 dígitos enteros. Escala por moneda explícita, no universal para futuras divisas. | PENDING de aprobación; rechazar desbordes y precisión no admitida en vez de truncar silenciosamente. |
| M-03 Tasas | Evaluar NUMERIC(28,12); tasa positiva y dirección explícita: unidades de moneda destino por una unidad origen. Guardar origen/destino, fecha efectiva, fuente y modificación manual. | PENDING de aprobación; ninguna tasa real o proveedor seleccionado. |
| M-04 Conversión | Destino antes de redondear = importe origen × tasa destino/origen. Conversión inversa con aritmética decimal y precisión de trabajo acordada; una división no terminante requiere política explícita de redondeo. No invertir mediante Number. | Propuesta de convención, no tipo de cambio vigente. Aprobar precisión y redondeo de división antes de usar inversas. |
| M-05 Redondeo | Evaluar HALF_UP al último paso del importe destino; mantener tasa e importe originales. No redondear resultados intermedios indiscriminadamente. | PENDING humano; definir empates, signos, acumulados y diferencias antes de aprobar. |
| M-06 Valoración | Mostrar por separado valor histórico del movimiento y valoración informativa a una fecha/tasa elegida; cambiar moneda principal no altera el hecho. Marcar referencia manual o vencida. | Criterios/antigüedad admitida PENDING; no asumir revalorización contable automática. |
| M-07 Signos y cantidades | Importes positivos con tipo/dirección de operación; ajustes con diferencia firmada explícita y motivo. | PROVISIONAL; cero, saldo negativo y límites por instrumento requieren decisión. |
| M-08 Tiempo | Instante de registro separado de fecha efectiva/contabilización; zona del usuario explícita para cortes y recurrencias. | Formatos, zona inicial y tratamiento de fin de mes PENDING. |

La fuente automática futura necesita criterios de confiabilidad, vigencia, licencia, región/costo y fallback manual. Una sugerencia de tasa debe mostrarse como referencia antes de confirmarse. No sustituir una tasa histórica ya utilizada.

## 3. Conceptos candidatos y separación de responsabilidades

| Concepto | Alcance conceptual |
| --- | --- |
| Usuario/perfil | Identidad propietaria, moneda principal, objetivos, conocimientos y preferencias. |
| Cuenta/instrumento | Banco, efectivo, ahorro, tarjeta o préstamo; moneda y pertenencia verificables. No implica conexión bancaria. |
| Hecho financiero | Tipo, importe/moneda, fechas, categoría, estado y vínculos de operación; historial auditable. |
| Operación compuesta | Transferencia o pago con efectos vinculados y un commit; no una secuencia de guardados independientes. |
| Obligación/cuota | Principal, interés y comisión explícitos; vencimiento y estado. No fórmula bancaria inferida. |
| Flotante/previsto | Autorización pendiente, ingreso/egreso esperado o plantilla; semántica de disponibilidad por aprobar. |
| Recurrencia | Configuración individual automática/manual y versión de regla; fecha de ocurrencia y prevención de repetición. |
| Presupuesto/meta | Plan y seguimiento; no una cuenta adicional que duplique ahorro. |
| Conciliación/corrección | Saldo observado, fecha, diferencia, motivo e historial; mecanismo definitivo pendiente. |
| Escenario | Horizonte, calendario, supuestos y resultados estimados separados de hechos. |
| Propuesta/confirmación | Contenido inmutable versionado, propietario, consentimiento aplicable, caducidad y consumo único. |
| Memoria estructurada | Preferencias/hechos selectivos, fuente, edición y borrado; no todas las conversaciones ni índice vectorial por defecto. |
| Acompañamiento | Etapa, misión y progreso separados del rango profesional, XP e identidad/autorización. |
| Progresión/comunidad | Rango activo e historia; perfil social privado por defecto y autorizaciones específicas. |
| Factura temporal | Objeto privado y estado de procesamiento/borrado; sin imagen original permanente. |

Son conceptos, no tablas ni contratos físicos definitivos. Cuchumbos, publicidad y pagos reales no se modelan para implementar durante el hackathon.

## 4. Clasificación financiera aprobada y semántica por completar

| Clase | Regla aprobada / distinción necesaria | Detalle pendiente |
| --- | --- | --- |
| Ingreso / gasto | Diferenciarlos de transferencias, préstamo, ahorro y ajustes; categoría y origen trazables. | Momento de reconocimiento y tratamiento exacto de reversos. |
| Transferencia | No es gasto interno; efectos atómicos en cuentas autorizadas. | Comisiones separadas y conversión multidivisa con sus diferencias. |
| Compra con tarjeta | Distinguir compra, estado flotante, saldo pendiente, corte y fecha de pago. | Si afecta disponible antes de contabilización y cómo se concilia autorización/cargo final. |
| Pago de tarjeta | No registrar de nuevo el gasto de la compra; separar principal, interés y comisión. | Aplicación de pago parcial, anticipos, orden de imputación, devolución y sobrepago. |
| Préstamo / cuota | Separar desembolso, deuda, principal, interés y comisión. | Fórmulas, tasas y calendarios bancarios solo si se conocen y aprueban; admitir registro explícito sin inventarlos. |
| Ahorro | Diferenciar cuenta de ahorro y meta; transferencia de ahorro no duplica gasto o patrimonio. | Asignación de reservas frente a liquidez disponible. |
| Reembolso | Vínculo con el hecho corregido y efecto distinto de nuevo ingreso según política aprobada. | Imputación a período/categoría, devolución parcial o posterior al pago. |
| Ajuste | Conciliación manual y corrección con causa e historia; no ingresos/gastos ordinarios por defecto. | Mecanismo de reverso/edición y auditoría compatible con borrado personal. |
| Recurrencia | Modo automático o confirmación manual por configuración individual; previsto no es contabilizado. | Días inexistentes, pausa, cambios, recuperación de ejecuciones omitidas y notificación. |

**Automatización y confirmación no son contradictorias:** una regla recurrente determinista autorizada/configurada por el usuario puede generar su ocurrencia según el modo elegido. Una nueva propuesta o modificación producida por IA siempre requiere su confirmación específica; la IA no se autoriza a sí misma ni cambia el modo de recurrencia. Aprobar cómo se registra esa autorización de regla en DEC-04.

## 5. Límites transaccionales propuestos

Evaluar un módulo financiero de servidor único, con un comando y una transacción corta por operación compuesta, o una alternativa RPC con privilegios diseñados. DEC-01/02 siguen PENDING de PoC. No mantener transacción abierta durante llamada IA, carga de archivo o espera de confirmación.

Propuesta para validar: identidad del servidor confiable → comprobar propietario de todas las entidades → validar contenido/versión/consentimiento → controlar idempotencia → aplicar efectos/auditoría en una transacción → responder con identidad de la operación. Reintentar tras timeout debe poder recuperar el resultado, sin repetir efectos. Las restricciones únicas, clave de idempotencia, control de versión y política de reintento deben probarse, no suponerse.

RLS es necesaria para tablas privadas expuestas mediante Data API; los caminos privilegiados pueden omitirla y necesitan autorización explícita y pruebas negativas. No permitir escrituras alternas que eludan reglas o confirmación. Ver [ARCHITECTURE](ARCHITECTURE.md).

## 6. Proyecciones y valoración de capacidad

Aprobado: horizontes semanales, quincenales, mensuales, anuales y personalizados; calendarios de ingresos/obligaciones configurables; capacidad basada en liquidez, obligaciones y metas; simulaciones independientes con un motor determinista común y alertas preventivas.

**PENDING humano:** distinguir recibido/previsto/incierto y excluir inciertos de la capacidad recomendada. Es propuesta explícita de SDD-02B (RF-04.08), no política definitiva.

**Fórmula preliminar para discusión, no aprobada:** un calendario calcula por cada fecha la liquidez inicial más entradas admitidas menos salidas comprometidas, con reservas de metas definidas sin duplicarlas. La capacidad diaria necesita decidir qué ingresos previstos admite, período/divisor, prioridad de obligaciones, reservas, flotantes y tratamiento de déficit. No implementar «saldo final dividido entre días» sin revisar saldos intermedios.

Ejemplo sintético independiente: liquidez 1000.00 HNL, obligación 1200.00 antes de un ingreso posterior de 500.00 produce un faltante temporal de 200.00 y cierre de 300.00. Un cierre positivo no elimina el déficit previo. Supuestos y riesgo deben mostrarse; no inventar un préstamo o ingreso para cubrirlo. La clasificación del ingreso incierto sigue pendiente.

## 7. Casos verificables y pendientes

Los oráculos sintéticos y VF-01 a VF-06 están en [TESTING](TESTING.md). M-01 a M-08 y las fórmulas se revisan antes de usar sus resultados como aceptación definitiva; no bloquean una exploración de plataforma que solo transporte importes exactos sin conversiones.

DEC-03/04: parámetros monetarios, instrumentos, flotantes y concurrencia; DEC-05: capacidad/calendarios/déficit; DEC-06/13: propuestas, memoria y auditoría/retención. La representación NUMERIC/cadenas es preferida, pero la arquitectura solo puede cerrarse con evidencia POC-01/02.
