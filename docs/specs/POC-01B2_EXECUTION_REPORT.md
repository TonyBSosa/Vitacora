# POC-01B.2 — Ejecución local y VF-01

Fecha: **2026-12-16**, America/Tegucigalpa; timestamps UTC de migraciones: 17 dic. Autorización: ejecución local POC-01B.2 y confirmación humana de la ruta **`D:/Vitacora/.private/poc-01b/fixture`**. Se corrigió mediante consulta la ruta ambigua escrita en la solicitud; no se creó `D:/Vitacora.private`.

**Veredicto técnico: PARTIAL.** VF-01, los tres ciclos de persistencia y rollback/recuperación de migraciones **pasaron**. Permanece bloqueado el lint de seguridad oficial por un error de quoting de AWS CLI/Finch en Windows. Se ejecutaron comprobaciones independientes de catálogo/permisos/SDK, pero no se presentan como ejecución completa del lint fallido. No se aprueba la arquitectura definitiva ni se avanza a cloud o POC-02.

## 1. Versiones efectivas

| Componente | Observado en esta ejecución |
| --- | --- |
| Node / npm del fixture | **24.24.0 / 11.21.3**, portable, PATH exclusivo de cada proceso. |
| Node / npm globales | **24.14.0 / 11.9.0**, conservados. |
| Git / AWS CLI | **2.52.0.windows.1 / 2.43.2**. |
| WSL / Finch / engine | **3.0.5.0**, distribución lima-finch en WSL 2; Finch **1.19.0**, containerd **2.2.1**. |
| Next / React / React DOM | **16.5.2 / 19.3.1 / 19.3.1**. |
| TypeScript | **5.9.3**. |
| Tipos Node / React / DOM / pg | **24.19.5 / 19.3.4 / 19.3.0 / 8.23.1**. |
| backend-client-js / auth-js / postgrest-js / db-js | **1.0.0** cada uno, familia `@aws-amplifygen3`. |
| Better Auth cliente / postgrest-js subyacente | **1.7.7 / @supabase/postgrest-js 2.111.0**. |
| pg / decimal.js | **8.23.1 / 10.6.0**. |
| PostgreSQL real | **17.12**, server_version_num **170012**, comprobado desde Next y SQL. |
| Backend local | Release **1.2.1**, digest verificado indicado abajo. Parche interno de Better Auth servidor no expuesto por la interfaz usada; no inferirlo de la versión cliente. |

Los **12 pins directos** coinciden con package-lock v3. Se revisaron **147 entradas** del lock, incluidas opcionales de otras plataformas: resoluciones públicas npm con integridad, sin scripts de instalación declarados. `npm ci --ignore-scripts` instaló 103 paquetes, auditó 104 y reportó **0 vulnerabilidades** en esa consulta; no es una garantía permanente de seguridad. No se instaló el adaptador de despliegue ni se cambió silenciosamente ninguna versión.

Hashes SHA-256 de los manifiestos instalados:

- package.json: `1d15746fe6d68720e97f19d26d09fd6873ed7762f6818836ef700ac41fdf16e3`.
- package-lock.json: `ed3814f8302254712f825a19408f3b5af96d8d2525d145c4617a3f9f43adeaa6`.

## 2. Arquitectura experimental ejecutada

Fixture técnico, **no funcionalidades definitivas de Vitácora**: Next App Router con pantalla mínima, dos rutas técnicas y un pool `pg` limitado a dos conexiones mediante `@aws-amplifygen3/db-js`. El pool se inicializa al recibir solicitudes, no durante build. PostgreSQL, gateway/Data API, auth y Mailpit fueron gestionados por `aws amplifygen3 local` sobre Finch.

Tabla sintética `public.poc01_values`: ID de caso, propietario text, moneda HNL/USD e importe **NUMERIC sin typmod**. No se aprobó NUMERIC(20,2), redondeo, FX, límites por instrumento ni fórmula bancaria. Grants SELECT/INSERT para authenticated y RLS de propietario desde la primera migración. Una identidad A sintética permite ensayar transporte Data API; no constituye una prueba A/B de POC-02.

Rutas verificadas:

- **SQL → pg/TypeScript → API Next → JSON**: NUMERIC se recibe como string; el endpoint devuelve importes textuales y rechaza un tipo monetario distinto.
- **Strings de entrada → SDK/Data API → NUMERIC → RPC SQL → SDK/TypeScript**: función `poc01_read_values`, **SECURITY INVOKER**, devuelve amount como text y conserva RLS.
- Cálculo SQL NUMERIC, decimal.js y oráculo independiente BigInt en centésimas. Los resultados esperados son literales; el oráculo no reutiliza el módulo de cálculo de la ruta ni decimal.js.

El SQL administrativo del servidor omite RLS; este fixture solo contiene datos sintéticos locales. Ese acceso no demuestra autorización del producto. No hay IA, registro de gastos, conversión, redondeo, tarjetas ni motor financiero implementados.

## 3. Comandos utilizados

Desde el fixture, con Node portable antepuesto **solo al PATH del proceso**, `AWS_AMPLIFY_CONTAINER_RUNTIME=finch`, `AWS_PROFILE=vitacora`, `AWS_REGION=us-east-2` y telemetría de Amplify/Next desactivada solo para esos procesos:

```powershell
aws amplifygen3 local init --type fullstack --app vitacora-poc01b --skip-install
npm.cmd install --package-lock-only --ignore-scripts --no-fund
# Revisión de pins, integridades, resoluciones y scripts del lock.
npm.cmd ci --ignore-scripts --no-fund
npm.cmd run typecheck
npm.cmd run build
npm.cmd run typecheck
npm.cmd run test:oracles
aws amplifygen3 local migration create --description "poc01 values"
# Completar SQL antes de run.
aws amplifygen3 local run --image-version 1.2.1 --port 3001 --db-port 5432 --gui-port 54323 --mail-port 8025 --profile vitacora --region us-east-2
npm.cmd run seed:once
npm.cmd run test:vf01
aws amplifygen3 local migration create --description "poc01 controlled failure"
aws amplifygen3 local migration create --description "poc01 after failure"
aws amplifygen3 local migration apply
node scripts/check-migrations.mjs failed
# Corregir únicamente el archivo que nunca llegó a aplicarse.
aws amplifygen3 local migration apply
node scripts/check-migrations.mjs recovered
aws amplifygen3 local migration apply
node scripts/security-check.mjs
aws amplifygen3 local db lint
```

Para cada ciclo: local stop → cierre del frontend registrado y comprobado → cero listeners → local run con los mismos parámetros → `POC_CYCLE=cycle1/cycle2/cycle3` → `npm.cmd run test:vf01`. Solo seed:once insertó el corpus; los verificadores no contienen reseed. Los scripts propios y todos los parámetros efectivos quedan conservados en el fixture privado.

En Windows local stop devuelve una advertencia y el PID del frontend, pero no lo termina. El helper `scripts/stop-fixture.ps1` verifica la cadena de ascendencia desde el listener 3000 hasta el PID registrado y comprueba la ruta exacta del fixture antes de `taskkill /PID <PID-propio> /T /F`. Nunca termina procesos node por nombre. Los comandos local run permanecen en primer plano y terminan con 1 al cerrar ese frontend; **ese código de cierre no se contabiliza como fallo de arranque**. El arranque se prueba con Ready, salud PostgreSQL y HTTP 200.

## 4. Resultados L-01 a L-06

| Gate | Resultado | Evidencia / límite |
| --- | --- | --- |
| L-01 | **PASS con limitación de tipos de dependencias** | Build 0, typecheck final 0, backend/frontend operativos, conector SQL correcto, bind mount del fixture D: utilizable. Typecheck inicial 2: tipos URLPattern de Next; configuración estándar generada por Next excluye comprobación interna de .d.ts mediante skipLibCheck. |
| L-02 | **PASS** | Diez filas conservadas en tres ciclos completos stop/run, sin reseed, mismo hash antes y después. |
| L-03 / VF-01 | **PASS para contrato de cadenas** | Diez casos, SQL/pg, API Next y Data API RPC; BigInt y decimal.js coinciden. Cuatro verificaciones completas: inicial y tres ciclos; cero discrepancias en esas rutas. La lectura NUMERIC directa queda rechazada por el control negativo. |
| L-04 | **PASS** | División por cero tras crear/insertar un marcador: no queda tabla ni fila parcial, migración posterior no ejecutada; corpus anterior intacto. |
| L-05 | **PASS** | Reparación del archivo nunca aplicado, dos migraciones posteriores aplicadas; repetir apply hizo cero cambios. Migración inicial preservada por hash. |
| L-06 | **PARTIAL** | Firma/revocación, puertos, costos acotados y evidencias saneadas comprobados. Controles SQL/RLS/permisos/SDK pasan. **Lint oficial bloqueado**, no declarado pasado. Sin certificación general de aislamiento/seguridad. |

No hay prueba obligatoria financiera omitida: el resultado parcial corresponde a la verificación de seguridad/tooling que no pudo completarse por el camino oficial. No se interpreta el máximo USD 10 como permiso cloud ni se cierran DEC-01/02.

## 5. Resultados individuales de VF-01

Cada fila pasó en la ejecución inicial y los tres reinicios. Las columnas SQL/pg, Next/TypeScript y Data API representan comparación **exacta de cadenas y tipo string**, incluida inspección del JSON bruto de Next y de la respuesta RPC antes de deserializarla. Decimal y BigInt se comparan con los mismos esperados literales, por implementaciones independientes.

| Caso | Moneda | Esperado literal | SQL/pg | Next/TS | Data API RPC | decimal.js / BigInt |
| --- | --- | --- | --- | --- | --- | --- |
| V01 | HNL | `0.00` | PASS | PASS | PASS | PASS / PASS |
| V02 | USD | `0.01` | PASS | PASS | PASS | PASS / PASS |
| V03 | HNL | `0.10` | PASS | PASS | PASS | PASS / PASS |
| V04 | USD | `0.20` | PASS | PASS | PASS | PASS / PASS |
| V05 | HNL | `0.30` | PASS | PASS | PASS | PASS / PASS |
| V06 | USD | `1.00` | PASS | PASS | PASS | PASS / PASS |
| V07 | HNL | `200.00` | PASS | PASS | PASS | PASS / PASS |
| V08 | USD | `800.00` | PASS | PASS | PASS | PASS / PASS |
| V09 | HNL | `1000.00` | PASS | PASS | PASS | PASS / PASS |
| V10 | USD | `9007199254740993.01` | PASS | PASS | PASS | PASS / PASS |

O-01: `0.10 + 0.20 = 0.30`; O-02: `1000.00 - 800.00 = 200.00`. Pasaron SQL, la ruta TypeScript con decimal.js y BigInt. La batería independiente inicial pasó **12/12**, sin omisiones. Se ensayó aritmética sintética, no un alta funcional de gasto.

**Control negativo real:** `.from('poc01_values').select('case_id,amount')` produce valores JavaScript number. V10 se serializa como **`9007199254740994`**, perdiendo exactitud; otros valores pierden escala textual. Esta forma **NO cumple** el contrato monetario y no se usa en la ruta aceptada. El JSON de la RPC text y Next conserva **`"9007199254740993.01"`**. No se hizo aritmética monetaria con Number. El PASS de VF-01 queda condicionado a mantener el contrato textual en toda superficie futura, no a la seguridad de una lectura NUMERIC arbitraria.

## 6. Persistencia

Una sola inserción inicial de diez filas mediante SDK/Data API. El verificador solo lee datos financieros. La identidad sintética puede iniciar una sesión nueva, sin recrear filas.

| Observación | Filas | SHA-256 del conjunto ordenado case_id/currency/amount | VF-01 |
| --- | --- | --- | --- |
| Inicial, antes de ciclos | 10 | `20eda086902b8f8d86a84dec39549604b14116f38741aeccd9d208a862550389` | PASS |
| Parada/arranque 1 | 10 | Mismo hash | PASS |
| Parada/arranque 2 | 10 | Mismo hash | PASS |
| Parada/arranque 3 | 10 | Mismo hash | PASS |

En cada parada se cerraron los servicios del fixture, se conservaron los volúmenes y se comprobaron sus puertos sin listeners. No hubo reset, destroy, recreación de esquema para ocultar pérdidas ni eliminación de evidencia. Los archivos vf01-initial/cycle1/cycle2/cycle3.json conservan el resultado individual completo, incluyendo el JSON de transporte saneado.

## 7. Migraciones y recuperación

1. **20261217041403_poc01_values.sql**: migración válida aplicada, diez datos insertados posteriormente.
2. **20261217041838_poc01_controlled_failure.sql**: crea tabla marcador, activa RLS, inserta 1 y divide por cero. apply devolvió **255**, error division by zero. Catálogo: tabla fallida ausente, tabla de la migración posterior ausente; registro de migraciones contiene solo la inicial. Los diez datos conservan su hash.
3. Se preservó el SQL fallido original en cases/ y hashes previos. Se cambió exclusivamente `select 1 / 0` por `select 1` en el archivo **todavía no aplicado**; no se editó la migración válida.
4. Recuperación: **2 aplicadas, 1 omitida, total 3**; ambos marcadores existen con una fila, sin afectar el corpus. Tercer apply: **0 aplicadas, 3 omitidas**. Después de los tres ciclos se volvió a comprobar el registro y los datos recuperados.

El rollback demostrado es **por archivo**, no del lote completo: la migración inicial y sus datos permanecen. No se incluyó COMMIT interno ni se probó una supuesta reversión automática del esquema al detener servicios.

## 8. Errores y soluciones

- **Tipos Next/TS:** typecheck inicial no encontró URLPatternInput/URLPatternOptions en .d.ts de Next 16.5.2 con TS 5.9.3. Next build agregó su configuración habitual, incluyendo skipLibCheck=true y allowJs; build y typecheck posterior pasaron. Se mantuvo strict=true para el fixture y todos los pins. **Límite:** no se afirma haber validado íntegramente los .d.ts de dependencias. Si se exige esa comprobación completa, revisar una corrección mínima de tipos/versiones antes de adoptarla; no se añadió un shim inventado ni se actualizó el stack.
- **Cierre del frontend Windows:** local stop no implementa cierre automático de su árbol. Se aplicó el cierre específico recomendado por la CLI después de probar propiedad; no se tocaron aplicaciones ajenas.
- **Lint oficial:** ejecución automática y `aws amplifygen3 local db lint` fallaron; este último devolvió **255**, kind lint_error, `bash: -c: line 106: unexpected EOF while looking for matching ...`. No es un resultado de lint limpio. No se modificó AWS CLI, Finch, firma, RLS ni IAM para evitarlo.
- **Comprobaciones independientes complementarias:** RLS activo en las tres tablas; políticas SELECT/INSERT por propietario; anon sin SELECT/INSERT; authenticated sin UPDATE/DELETE; RPC invoker con search_path fijo. SDK: lectura anónima rechazada con **401**, lectura propia de diez filas correcta. **No sustituyen toda la cobertura del lint ni POC-02.**
- **Diagnóstico de almacenamiento:** Finch 1.19.0 no ofrece `system df`; se usaron medidas reales de disco del host y tamaño lógico del fixture, sin instalar herramientas adicionales. No se inventó un tamaño de volumen.
- **Versión del auth administrado:** la imagen no expuso su parche mediante la consulta de metadatos intentada. Se identifica la distribución por digest y se informa la versión cliente por separado.

## 9. Imagen, privacidad y recursos observados

Backend oficial **1.2.1**:

`sha256:760a68b281f797d8b518916d68cfd2ca5e664f8bb1f0aa50ecfbd3a037a15f72`

Coincide con POC-01A y con Config.Image del contenedor real. La CLI fijó la release, verificó su firma sin opciones de bypass y registró **revocation_checked=true en los cuatro arranques** mediante el perfil existente. No se modificó IAM. Mailpit observado:

`sha256:8d1ffed07487598af2ddc22b656a0417917d46d0def5b273c4c14f30863eba3c`

Se verificaron tanto HostConfig.PortBindings de ambos contenedores como listeners Windows: **127.0.0.1** en 3000, 3001, 5432, 54323, 1025 y 8025. No hubo publicaciones wildcard observadas. Estado y credenciales locales permanecen en rutas ignoradas; no se copian URI/password, tokens o identificadores AWS a este informe.

| Medición | Inicio | Muestra con ciclo 3 operativo |
| --- | --- | --- |
| RAM libre host | 4.17 GiB | **4.64 GiB**; otra muestra durante la ejecución: **2.42 GiB** |
| vmmemWSL, working set | No tomado en el inicio de esta etapa | **1075.5 MiB**; otra muestra: **1945.6 MiB** |
| Árbol frontend propio, working set | No iniciado | **363.6 MiB** |
| C: libre | 93.85 GiB | **94.21 GiB** |
| D: libre | 871.54 GiB | **870.95 GiB** |
| Fixture, tamaño lógico | No existía | **606575117 bytes**, incluidas dependencias/cachés/evidencia hasta esa muestra |

Son muestras, **no máximos garantizados** ni diferencias atribuibles exclusivamente a la PoC. Memoria/disco tienen actividad concurrente y WSL libera caché; no se infiere consumo negativo por aumentar el espacio libre en C:. No se cambiaron límites WSL ni se cerraron otras aplicaciones.

## 10. Costos

**USD 0 previstos de licencias/infraestructura utilizados en la prueba**, sin recursos cloud creados, despliegues ni inferencias. Se usaron paquetes y registro público, contenedores locales y lecturas de revocación Signer; AWS documenta [Signer sin cargo adicional para ECR/contenedores](https://docs.aws.amazon.com/signer/latest/developerguide/Welcome.html). No se consultó la factura/saldo global ni se asegura que la cuenta completa tenga gasto cero. Internet, electricidad y almacenamiento local no monetizados.

El máximo presupuestario anterior no se utilizó como autorización de pago. No se llamó Bedrock ni se crearon S3, bases cloud, funciones, perfiles de firma o políticas IAM.

## 11. Evidencia de AWS Agent Toolkit y conservación

Se ejecutó `aws agent-toolkit list-installed-skills --agent codex` y confirmó **aws-amplify v3**. Se leyeron SKILL.md y referencias de arranque local, SDK, auth, SQL y migraciones y se aplicaron init después del frontend, skip-install, conector oficial, firma/revocación y migraciones por archivo. El MCP AWS respondió a consulta documental de Gen 3/Data API; no se usó para aprovisionar. Los comandos locales se ejecutaron mediante la CLI instalada porque necesitan el filesystem y runtime de este equipo.

SHA-256 de la skill usada: **14ff3d0279a0b3cd783ef6f13881cd97fbfe05a9ff7fe2bf0679a6974cfff551**. Evidencia privada en el fixture:

- evidence/sanitized/: aws-toolkit.json, skill-hashes.json, effective-versions.json, image-verifications.json y execution-summary.json.
- seed-once.json, vf01-*.json, migrations-failed/recovered.json, security-catalog.json y stop-*.json.
- evidence/raw/: logs reales de instalación, build, CLI, arranques, fallos y recuperación. **No publicar logs brutos**, estado ni .secrets. Los hashes de archivos/dataset no convierten sus secretos en publicables.

Los esperados literales, oráculo BigInt, scripts revisados, lockfile y SQL fallido original permanecen conservados. No se creó un commit para identificar la prueba.

## 12. Bloqueadores pendientes

**Pendiente antes de declarar PASS completo:** resolver el lint oficial Windows/Finch o revisar/aprobar una comprobación equivalente completa; las verificaciones complementarias aquí descritas tienen alcance limitado. No se cambió unilateralmente la CLI fijada.

Antes de cerrar arquitectura: POC-02 para sesiones, aislamiento A/B/anónimo, bypass administrativo y transacciones. Mantener importes como cadenas también en futuras funciones/RPC; la lectura NUMERIC JSON directa mostró pérdida real. Revisar tipos de dependencias si se exige typecheck sin skipLibCheck. No aprobar por este informe redondeo, FX o reglas bancarias. Cloud sigue sin autorización.

## 13. Parada y cierre

Los tres ciclos y sus pruebas concluyeron. **Parada final verificada**: local stop devolvió 0 y retiró los contenedores descartables del fixture; se cerró el árbol de frontend cuya propiedad se había comprobado. `finch ps -a` no muestra contenedores restantes del fixture y no hay listeners en sus seis puertos. `finch volume inspect` confirma conservado **amplify_vitacora-poc01b-a94f53_data**. No se exige que los contenedores queden en estado stopped: esta CLI los retira, manteniendo el volumen.

Muestra posterior a la parada, 22:33:26: RAM libre **5.63 GiB**, C: **94.22 GiB** y D: **870.95 GiB** libres. No se ejecutó reset, destroy, prune ni eliminación de volúmenes o evidencias. Finch/WSL compartidos se conservan para otros usos; solo se detuvieron los servicios propios del fixture.

Verificación de preservación: **37 archivos públicos preexistentes sin cambios por SHA-256**, **90 configuraciones/locks de MIO intactos**, Node global y LICENSE con sus hashes anteriores. Este informe es el único archivo público añadido; fixture y evidencia permanecen ignorados por Git. No hubo staging, commits, push ni despliegues. El manifiesto privado de procedencia registra hashes del código experimental, lockfile, dataset y evidencias saneadas.

El resultado PARTIAL no autoriza cloud ni POC-02. Se detiene esta etapa y se espera revisión humana.
