# POC-01B.3 — Resolución del bloqueo y cierre local

Fecha: **2026-12-16**, America/Tegucigalpa. Continúa [POC-01B.2](POC-01B2_EXECUTION_REPORT.md), conservado como informe histórico. Fixture reutilizado: `D:/Vitacora/.private/poc-01b/fixture`.

**Veredicto consolidado: PASS del alcance local L-01 a L-06, con workaround de transporte y advertencias justificadas.** El lint oficial se ejecutó íntegramente sobre `public`: **0 errores, 2 warnings y 2 info**, salida 0 con `--fail-on error`. No es un lint sin hallazgos: `--fail-on warning` devuelve **255**. El comando sin workaround continúa afectado por la incompatibilidad Windows/Finch. Este resultado no valida cloud, POC-02, aislamiento entre usuarios ni la arquitectura definitiva.

## 1. Causa raíz y reproducción

Entorno efectivo conservado: **AWS CLI 2.43.2, Finch 1.19.0, Node portable 24.24.0 y npm 11.21.3**. No se actualizaron herramientas ni dependencias. Las demás versiones y el digest del backend **1.2.1** permanecen como en POC-01B.2.

El bloqueo está en el **transporte del SQL como argumento de comando entre Windows y Finch/Lima/WSL**, antes de que PostgreSQL pueda evaluarlo:

1. El código oficial de AWS CLI genera por separado las consultas de catálogo y seguridad. `psql_sql_args` utiliza `psql -c <SQL>` para consultas de hasta **8192 bytes UTF-8**; para consultas mayores utiliza **`psql -f -`**, entrada estándar y el script oficial con base64/`\gexec`. Esto conserva el envío del SQL como una consulta y comprueba que stdin fue leído. Fuente: [dbexec_core.py de AWS CLI 2.43.2](https://github.com/aws/aws-cli/blob/2.43.2/awscli/customizations/amplifygen3/dbexec_core.py).
2. Con el selector habitual `public`, el SQL completo de seguridad mide **7139 bytes** y toma la ruta `-c`. El CLI falla con **255 / lint_error**: `bash: -c: line 106: unexpected EOF while looking for matching ...`. La ejecución directa del mismo argumento mediante el Finch instalado devuelve **2**, con el mismo error de bash.
3. **El mismo SQL, sin cambiar un byte**, enviado por stdin con el mecanismo oficial, devuelve **0** y sus cuatro hallazgos. SHA-256 compartido entre ambos transportes: `5d528a3823190c190601e6c87d74b2bb81087685c64cb1c75711e2441328111c`. Se conservó el marcador `amplifygen3: psql is reading the SQL` en stderr.
4. Consultas pequeñas, un comentario con apóstrofo y fragmentos de expresiones regulares funcionan. Por tanto, no basta atribuir el fallo a cualquier comilla simple ni a SQL inválido del fixture. No se ha aislado la rutina interna exacta de escape del proveedor; tampoco se afirma un límite interno de longitud que no se haya medido. La incompatibilidad de transporte de esta consulta concreta queda reproducida y separada de la base de datos, permisos y código financiero.

El flujo de lint y sus umbrales se revisó en [db_commands_core.py](https://github.com/aws/aws-cli/blob/2.43.2/awscli/customizations/amplifygen3/db_commands_core.py); el cliente local usa el `psql` del contenedor, usuario `65534:65534`, `-X`, `ON_ERROR_STOP=1` y `VERBOSITY=verbose`, según [local/_db.py](https://github.com/aws/aws-cli/blob/2.43.2/awscli/customizations/amplifygen3/local/_db.py). No se imprimieron contraseñas para reproducirlo.

## 2. Solución mínima aplicada

Se añadió **solo al fixture privado** `scripts/lint-official.ps1`. Ejecuta el CLI instalado sin modificarlo, con el argumento documentado `--schema`: una lista de **1500 repeticiones de `public`**. El parser oficial conserva las repeticiones y las consultas usan pertenencia mediante `ANY(ARRAY[...])`; repetir el mismo elemento conserva el conjunto auditado. Una consulta independiente a PostgreSQL confirmó que el conjunto distinto sigue siendo exactamente `public`.

La repetición aumenta el tamaño de las consultas y hace que **el propio CLI seleccione su transporte oficial por stdin**:

| Generador oficial | `public` una vez | `public` 1500 veces | Transporte seleccionado con workaround |
| --- | ---: | ---: | --- |
| Catálogo | 1394 bytes | 31374 bytes | `-f -`, stdin |
| Seguridad | 7139 bytes | 37119 bytes | `-f -`, stdin |
| plpgsql_check, si estuviese disponible | 422 bytes | 15412 bytes | `-f -`, stdin |

Se exportaron los generadores **sin modificar sus funciones**, desde la fuente oficial fijada a 2.43.2, utilizando Python **3.9.25 ya presente en lima-finch**. La exportación sirve para verificar tamaños, hashes y selección de transporte; el resultado aceptado lo produjo **`aws amplifygen3 local db lint`**, no un reemplazo del linter. El SQL de seguridad original enviado por stdin y el comando oficial con selector repetido producen exactamente los mismos cuatro hallazgos, incluidos mensajes y niveles.

Es un **workaround experimental verificado para estas versiones**, no una recomendación publicada ni garantía del proveedor. El helper rechaza otra versión de AWS CLI: ante una actualización deberá revisarse el código y repetirse la prueba de transporte. Se mantienen `--level info`, el esquema completo y los controles; no se filtraron objetos ni se cambiaron RLS, grants, políticas, funciones o migraciones.

Un ensayo previo de adaptador ejecutable privado quedó bloqueado por **Control de aplicaciones de Windows, WinError 4551**. Se descartó como solución; se conservaron su fuente y evidencia, sin desactivar la política ni intentar ejecutar de nuevo el binario bloqueado. La solución final solo utiliza AWS CLI/Finch existentes y sus argumentos normales; no necesita ese adaptador.

## 3. Comandos ejecutados

Desde el fixture, con configuración exclusiva del proceso:

```powershell
$env:Path='D:\Vitacora\.private\toolchains\node-v24.24.0-win-x64;'+[Environment]::GetEnvironmentVariable('Path','Machine')+';'+[Environment]::GetEnvironmentVariable('Path','User')
$env:AWS_AMPLIFY_CONTAINER_RUNTIME='finch'
$env:AWS_AMPLIFY_TELEMETRY='0'
$env:NEXT_TELEMETRY_DISABLED='1'
$env:AWS_PROFILE='vitacora'
$env:AWS_REGION='us-east-2'

aws amplifygen3 local run --image-version 1.2.1 --port 3001 --db-port 5432 --gui-port 54323 --mail-port 8025 --profile vitacora --region us-east-2
# En otro proceso con la misma configuración, tras Ready:
aws amplifygen3 local db lint --level info --fail-on error
# Reproduce el bloqueo; salida 255.

wsl.exe -d lima-finch --exec python3 /mnt/d/Vitacora/.private/poc-01b/fixture/tools/export-official-lint.py
node tools/lint-transport-probe.mjs
& .\scripts\lint-official.ps1 -FailOn error
& .\scripts\lint-official.ps1 -FailOn warning
wsl.exe -d lima-finch --exec python3 /mnt/d/Vitacora/.private/poc-01b/fixture/tools/compare-official-lint.py
```

El comando de aceptación, expandido, es:

```powershell
$schemas=(@('public')*1500)-join ','
aws amplifygen3 local db lint --schema $schemas --level info --fail-on error
```

La documentación oficial admite listas de esquemas, niveles y `--fail-on`: [referencia CLI](https://docs.aws.amazon.com/cli/latest/reference/amplifygen3/local/db/lint.html) y [base de datos local](https://docs.aws.amazon.com/amplify/latest/userguide/backend-local-database.html). La referencia web puede corresponder a una versión posterior; el comportamiento experimental y la fuente analizada aquí son **2.43.2**. No se actualizó el CLI para coincidir con la web.

## 4. Resultados del lint y disposición de hallazgos

`plpgsql_check` **no está instalado**. Se ejecutó el fallback oficial de catálogo y, siempre, el SQL completo de seguridad; no se instaló una extensión ni se presenta el resultado como análisis experimental de plpgsql_check. `--level info` incluye los niveles superiores, también performance; el resultado contiene únicamente estos cuatro hallazgos:

| Objetos | Hallazgo | Cantidad / nivel | Comprobación y disposición |
| --- | --- | --- | --- |
| `poc01_after_marker`, `poc01_failed_marker` | `no_api_grant` | 2 warnings | Marcadores administrativos de recuperación de migraciones; no están destinados a la Data API. Ninguno concede permisos de tabla **ni columna** a anon/authenticated. Se conserva la denegación; no se conceden permisos para silenciar el aviso. El propio mensaje oficial contempla este caso como intencional cuando no se desea acceso por Data API. |
| Los mismos dos marcadores | `rls_enabled_no_policy` | 2 info | RLS activo, sin políticas y sin grants de API: acceso cerrado. No representan tablas funcionales incompletas ni pérdida de datos. Se conserva su finalidad técnica y se registra el aviso. |

**Cero errores y ningún hallazgo pendiente de corrección que exponga datos en el fixture observado.** No hubo cambios de esquema ni de permisos. Estas disposiciones no autorizan trasladar marcadores o excepciones al modelo definitivo.

Prueba positiva: `--fail-on error` devuelve **0**. Control negativo: `--fail-on warning` conserva los cuatro hallazgos y devuelve **255 / lint_failed**. No se cambió el umbral de una política previa para obtener el resultado. La igualdad con las cuatro filas del SQL completo confirma que el workaround no oculta hallazgos.

## 5. Regresión necesaria y evidencia conservada

| Comprobación | Resultado en esta etapa |
| --- | --- |
| Arranque con imagen 1.2.1 | Backend y Next Ready. Firma verificada y **revocation_checked=true**, sin bypass. |
| Transporte problemático / transporte corregido | Mismo SQL de seguridad: argumento falla 2; stdin pasa 0. CLI normal falla 255; CLI con workaround pasa 0. |
| Cobertura del selector | Solo `public`, mismo conjunto comprobado en PostgreSQL; cuatro hallazgos idénticos entre SQL original y CLI. |
| Umbral de fallo | El control con warnings devuelve 255, como se esperaba. |
| Permisos de los dos objetos advertidos | RLS activo; sin privilegios de tabla/columna para ambos roles de API. |
| Corpus persistido, lectura SQL sin reseed | **10 filas**, mismo hash que en POC-01B.2: `20eda086902b8f8d86a84dec39549604b14116f38741aeccd9d208a862550389`. |
| Exposición local antes de parar | Los seis listeners del fixture limitados a **127.0.0.1**. |

Se preservaron por hash los **33 archivos fuente** identificados en el manifiesto de POC-01B.2, incluidos manifiestos, rutas, oráculos y migraciones. Los nuevos archivos son auxiliares de diagnóstico/lint; no forman parte del build de la aplicación. **No se repitieron build/typecheck, tres ciclos de persistencia, batería financiera ni migraciones exitosas**, pues ninguna de sus entradas o rutas cambió. Sus resultados se heredan con trazabilidad del informe y evidencias anteriores; no se presentan como nuevas ejecuciones.

## 6. Precisión NUMERIC y evidencia para DEC-03

El control negativo de POC-01B.2 queda explícitamente incorporado a este cierre: la lectura directa `.from('poc01_values').select('case_id,amount')` devuelve importes como **JavaScript number**. Para V10, **`9007199254740993.01` termina serializado como `9007199254740994`**; se pierde precisión y, en otros casos, escala textual. Se documenta el comportamiento de la ruta observada, sin atribuir a PostgreSQL NUMERIC una pérdida interna no demostrada ni localizar sin evidencia qué capa exacta convierte el valor.

El contrato técnico validado por **VF-01** es:

- PostgreSQL conserva **NUMERIC**; el driver `pg` entrega strings en la ruta probada.
- Entrada/salida monetaria de API Next y SDK/Data API RPC utiliza **cadenas decimales**, incluida inspección del JSON bruto. La RPC devuelve `amount` como **text**, es **SECURITY INVOKER** y conserva RLS.
- TypeScript calcula con **decimal.js**, compara contra literales y contra **BigInt independiente**; no convierte importes a Number. O-01 y O-02 coinciden exactamente.
- Los diez casos, incluido V10 superior al entero seguro de JavaScript, conservan cadenas exactas por las rutas aceptadas. La lectura NUMERIC JSON directa es una **ruta rechazada**, no una excepción admitida al contrato.

Trazabilidad: [DEC-03](../decisions/README.md), propuesta **M-01** en [DATA_MODEL](../DATA_MODEL.md), gate **VF-01** de [TESTING](../TESTING.md), resultados individuales y cuatro observaciones persistentes en [POC-01B.2, secciones 5 y 6](POC-01B2_EXECUTION_REPORT.md). Los archivos `vf01-initial/cycle1/cycle2/cycle3.json` conservan respuestas y verificaciones saneadas; no se volvieron a ejecutar aquí.

**Implicación para la futura arquitectura:** adoptar interfaces monetarias textuales verificables en toda superficie y probar cada nueva consulta/RPC antes de aceptarla; no asumir que seleccionar NUMERIC por Data API cumple ese contrato. Esto es evidencia experimental para revisar DEC-03, **no un cierre unilateral de la decisión ni aprobación del esquema físico**. No valida escala final, redondeo, FX, límites, fórmulas bancarias, concurrencia o autorización A/B. Esos pendientes permanecen en sus documentos.

## 7. Toolkit, evidencias y conservación

Se utilizó la skill instalada **aws-amplify v3**, especialmente `backend-database-local.md` y `backend-troubleshooting-commands.md`, además de documentación oficial consultada mediante **AWS MCP**. `aws agent-toolkit list-installed-skills --agent codex` confirmó su instalación, salida **0**. SHA-256 de SKILL.md: `14ff3d0279a0b3cd783ef6f13881cd97fbfe05a9ff7fe2bf0679a6974cfff551`. Los comandos locales requieren el filesystem/runtime del equipo, conforme a la propia skill; no se utilizó MCP para aprovisionar.

Evidencia privada nueva, conservada bajo `fixture/evidence/closure/`:

- `vendor/`, `official-sql/provenance.json`: fuentes oficiales fijadas, SQL y hashes/tamaños/transporte; fuente AWS `dbexec_core.py` SHA-256 `75bfdbc6e51d129b6f268d66604d40c94b181d51c2a3650e6346a7b2891831bd`.
- `lint-baseline.log`, `transport-probe.json`, `probe-*.csv/.stderr`: reproducción y comparación de transportes.
- `lint-official-fail-on-error.json`, `lint-official-fail-on-warning.json` y archivos `*-status.json`: salidas reales y códigos. El segundo log contiene hallazgos y el objeto de error esperado; no es un único documento JSON.
- `lint-comparison.json`, `preservation.json`, `agent-toolkit.log`, `local-run.log` y evidencia de parada; manifiesto de cierre separado del manifiesto histórico de POC-01B.2.

Se conservaron **38 archivos públicos preexistentes**, **90 configuraciones/locks de MIO**, Node global, Finch instalado y LICENSE sin cambios por SHA-256. El único archivo público nuevo de esta etapa es este informe. `.private/` continúa ignorado por Git; no se publican logs brutos, credenciales, estado local ni identificadores de cuenta. No hubo staging, commits, push, despliegues ni cambios en Windows.

## 8. Parada, costos y veredicto consolidado

La parada usa el helper existente:

```powershell
& .\scripts\stop-fixture.ps1 -Label closure-final
```

Este comprueba la propiedad del árbol del frontend antes de cerrarlo, ejecuta `local stop` y verifica que no queden listeners. Los contenedores descartables pueden ser retirados por la CLI; **el volumen de datos y todas las evidencias se conservan**. Finch/WSL compartidos permanecen disponibles. El cierre del frontend termina el proceso `local run` con 1, comportamiento conocido y separado del arranque exitoso.

**Parada completada y verificada**: helper/`local stop` **0**, árbol propio del frontend cerrado, **cero listeners** en los seis puertos y **cero contenedores del fixture**. `finch volume inspect` devuelve **0** y confirma conservado `amplify_vitacora-poc01b-a94f53_data`. Muestra final a las **22:55:27**: RAM libre host **6.24 GiB**, vmmemWSL **721.6 MiB**, C: **94.21 GiB** y D: **870.95 GiB** libres; son muestras compartidas, no máximos ni consumo atribuible exclusivamente al fixture.

| Gate local | Consolidado y procedencia |
| --- | --- |
| L-01 | **PASS**, evidencia B.2 conservada; sigue la limitación documentada de tipos de dependencias/skipLibCheck. |
| L-02 | **PASS**, tres ciclos B.2; hash del corpus comprobado nuevamente sin reseed. |
| L-03 / VF-01 | **PASS para el contrato de cadenas**, resultados B.2 conservados; lectura directa NUMERIC/number rechazada. |
| L-04 | **PASS**, rollback por archivo B.2; sin cambios ni repetición innecesaria. |
| L-05 | **PASS**, recuperación/no-op B.2; migraciones preservadas. |
| L-06 | **PASS con advertencias justificadas**, ahora incluye ejecución real del lint oficial mediante workaround, no solo controles complementarios. |

**USD 0 previstos de infraestructura/licencias de esta ejecución**: consultas documentales, registro público, comprobación de revocación autorizada y runtime local. No se crearon recursos cloud, se modificó IAM ni se ejecutaron inferencias. No se consultó la factura global; este informe no certifica gasto cero de toda la cuenta.

Permanece una incompatibilidad del proveedor en el transporte habitual de la consulta de seguridad. El workaround verificado permite completar el lint local, pero no corrige el CLI/Finch instalado ni su lint automático tras futuras migraciones. Si cambia el esquema, ejecutar explícitamente el helper y revisar todos los hallazgos. Alternativas futuras: versión corregida del proveedor, previa aprobación del cambio y regresión, o evaluación separada de un entorno Linux compatible; ninguna se instaló o cambió aquí.

**POC-01 local queda técnicamente PASS bajo las condiciones explícitas anteriores; POC-01 completo L+C no se declara PASS.** No se cierra DEC-01/02 ni se interpreta este cierre como certificación general de seguridad. Se detiene la etapa y se espera aprobación humana antes de **POC-01C** o cualquier otro avance.
