# POC-01A — Preflight y preparación del entorno local

Fecha: **2026-12-16**. Repositorio: `D:/Vitacora`, rama `main`, sin commits. Autorización: solicitud humana POC-01A, posterior a la aprobación de SDD-02B. Presupuesto objetivo: **USD 0**.

**Veredicto: preparación documental completada; NO listo para ejecutar POC-01B todavía.** Se identificaron herramientas reutilizables y una ruta compatible, pero faltan habilitar WSL 2, instalar y comprobar un runtime, actualizar Node dentro de su rama LTS y autorizar dependencias/fixture. La matriz de paquetes tiene versiones exactas propuestas; los componentes internos administrados quedan fijados por imagen, con sus versiones efectivas pendientes de observación. No se ejecutó ninguna PoC.

Convenciones: **VERIFICADO** significa observado mediante lectura/comando de diagnóstico o consulta de metadatos; **DOCUMENTADO** significa descrito por el proveedor; **PROPUESTO** es el diseño para revisión; **PENDIENTE** requiere autorización o una prueba futura. Compatibilidad declarada por paquetes no equivale a ejecución verificada.

## 1. Contexto revisado y límites de esta etapa

Se revisaron [AGENTS](../../AGENTS.md), [README](../../README.md), el [índice documental](../README.md), [visión](../PRODUCT_VISION.md), [requisitos](../REQUIREMENTS.md), [SDD02B_REPORT](../SDD02B_REPORT.md), [ARCHITECTURE](../ARCHITECTURE.md), [DATA_MODEL](../DATA_MODEL.md), [TESTING](../TESTING.md), [POC-01](POC-01-amplify.md), [POC_PROTOCOL](POC_PROTOCOL.md), el [registro DEC-01 a DEC-17](../decisions/README.md) y los [riesgos del roadmap](../ROADMAP.md). No se modificaron esas fuentes.

POC-01A habilita diagnóstico y diseño; sustituye la prohibición previa de hacer preflight, pero conserva la parada antes de instalar o ejecutar. DEC-01/02 continúan pendientes de evidencia POC-01/02. Los parámetros monetarios M-01 a M-08 siguen en su estado vigente. Este informe no selecciona la arquitectura definitiva, ni demuestra autenticación, aislamiento, consistencia financiera o disponibilidad cloud.

Único archivo de entrega: este informe. No se crearon fixture, manifiestos, lockfile, migraciones, código, instaladores ni evidencias brutas en el repositorio.

## 2. Estado real del entorno

### 2.1 Sistema, virtualización y recursos — VERIFICADO

| Elemento | Resultado observado | Interpretación / límite |
| --- | --- | --- |
| Sistema operativo | CIM: Microsoft Windows 11 Home, `10.0.26300`, x64. Registro: edición `Core`, DisplayVersion `26H2`, build `26300.10251`. | El campo histórico ProductName del registro dice Windows 10 Home; no prevalece sobre CIM para identificar Windows 11. No se verificó canal Insider ni certificación específica de este build por los proveedores. |
| Arquitectura | SO y proceso x64; sistema x64-based PC. | Elegir instaladores Windows x64 y contenedores Linux amd64. |
| CPU | 14 núcleos, 20 procesadores lógicos. | Capacidad nominal suficiente; sin medición de carga del fixture. |
| Hipervisor | `HypervisorPresent=true`; systeminfo detecta hipervisor y seguridad basada en virtualización en ejecución. | Hay virtualización activa. Los indicadores CIM de firmware/SLAT/VMMonitor aparecieron false mientras el hipervisor oculta sus requisitos; no permiten concluir que BIOS/UEFI tenga la virtualización desactivada. No se propone cambiar BIOS ni deshabilitar VBS. |
| Características Windows | `Win32_OptionalFeature`: WSL y VirtualMachinePlatform tienen `InstallState=2`, deshabilitadas. Hyper-V-All y Containers sin fila. | La correspondencia 2 = Disabled está [documentada por Microsoft](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-optionalfeature). Hyper-V completo no es requisito de la ruta WSL 2 propuesta. |
| Consulta administrativa | `Get-WindowsOptionalFeature -Online` requiere elevación y no pudo consultar con el token disponible. | Se obtuvo el estado por CIM de solo lectura; no se abrió UAC ni se habilitó ninguna característica. |
| RAM | Aproximadamente 15.73 GiB utilizables; 4.28 GiB libres en la muestra. | La capacidad física supera el mínimo recomendado de Finch. El margen libre es ajustado para VM + Next.js + IDE; falta medir el conjunto. No se cerraron aplicaciones. |
| Almacenamiento | C: NTFS, 474.72 GiB total, 100.14 GiB libres. D: NTFS, 1863.00 GiB total, 871.64 GiB libres. | Espacio nominal suficiente. Las imágenes/VM pueden ocupar C: aunque el fixture esté en D:. Reservar inicialmente 20 GiB libres en C: como margen operativo propuesto, no tamaño medido de las imágenes. |
| Puertos TCP | Sin listeners observados en 3000, 3001, 5432, 54323, 1025 y 8025. | Disponibles en esa muestra; no son reservas. Revalidar justo antes del arranque. No se comprobó conectividad de un backend inexistente. |
| Servicios/procesos | Sin coincidencias de Docker, Finch, containerd, WSL/Lxss, vmcompute/vmms/hns en el inventario consultado; sin procesos de esos runtimes. LanmanServer en ejecución y arranque automático. | No hay engine operativo demostrado. Ausencia de filas no prueba ausencia de cualquier instalación portable. |

### 2.2 WSL y búsqueda de runtimes — VERIFICADO, búsqueda acotada

Existe `%WINDIR%/System32/wsl.exe`, pero `wsl --version`, `wsl --status` y `wsl --list --verbose` informan que WSL no está instalado; salidas distintas de cero (1, 50 y 1). No apareció paquete WSL en la consulta Appx ni registro de distribuciones en HKCU/Lxss. **No hay WSL 2 operativo ni una distribución utilizable verificada**; no se pueden enumerar distribuciones mediante un subsistema que no arranca.

Se consultaron comandos en PATH, servicios, procesos y entradas de desinstalación HKLM/HKCU, incluidas las de 32 bits. Se buscaron `docker.exe`, `Docker Desktop.exe`, `com.docker.backend.exe`, `finch.exe` y `podman.exe` en Program Files, Program Files (x86) y LocalAppData/Programs. También se comprobaron las ubicaciones habituales de Docker/Finch bajo el perfil, LocalAppData, Scoop y Chocolatey cuando existían. **No se encontraron binarios ni registros de instalación coincidentes en ese ámbito.** La conclusión no se basa solo en PATH; tampoco pretende cubrir todos los discos, otras cuentas o instalaciones portables en ubicaciones arbitrarias.

Docker Desktop no se detectó; Docker Engine/containerd no se detectaron como servicios o procesos; Finch no se detectó. No hay runtime existente identificado que se pueda reutilizar sin instalar. No se ejecutaron comandos de arranque ni se añadieron rutas al PATH.

### 2.3 Herramientas reutilizables — VERIFICADO

| Herramienta | Versión efectiva | Ubicación general / estado |
| --- | --- | --- |
| Git | `2.52.0.windows.1` | Program Files/Git; responde a versión. |
| Node.js | `24.14.0` | Program Files/nodejs; responde a versión. |
| npm | `11.9.0` | Mismo directorio; se usó `npm.cmd` sin cambiar ExecutionPolicy. |
| AWS CLI | `2.43.2`, Python `3.14.10`, Windows/11, AMD64 | Program Files/Amazon/AWSCLIV2; grupos agent-toolkit y amplifygen3 disponibles. |
| AWS Agent Toolkit | Grupo integrado en AWS CLI `2.43.2`; sin versión independiente observada | `list-installed-skills` reconoce aws-amplify para Codex y Universal. |
| Skill aws-amplify | `version: 3` en su cabecera | Instalación local compartida `.agents/skills/aws-amplify`; archivos leídos, no actualizados. |

El perfil `vitacora` y región `us-east-2` son contexto confirmado del proyecto. No se consultaron identidad STS, credenciales, apps, cuotas, créditos ni recursos de la cuenta. Su vigencia y permisos efectivos siguen pendientes. AWS MCP conserva su bloqueo histórico; no se lanzó el proxy ni se intentó eludir controles de Windows.

Las consultas HTTP del proceso restringido fallaron inicialmente por DNS; se repitieron como lecturas autorizadas de metadatos públicos fuera de ese aislamiento y respondieron. Esto verifica acceso a npm, GitHub, Node y manifiestos ECR Public desde ese contexto, no descarga completa de imágenes, conectividad desde WSL ni acceso autenticado a Signer.

## 3. Bloqueadores y runtime recomendado

### 3.1 Elección — PROPUESTO

**Finch 1.19.0 sobre WSL 2, paquete WSL 3.0.5.0 x64.** Amplify admite oficialmente Docker y Finch; Docker es el valor predeterminado y Finch requiere selección explícita. La CLI comprueba que el ejecutable seleccionado esté en PATH y que su `info` funcione; no cambia automáticamente al otro runtime. [AWS: Docker y Finch](https://docs.aws.amazon.com/amplify/latest/userguide/backend-local-runtimes.html).

Finch documenta Windows 11 x86-64, WSL 2, instalación con privilegios administrativos y recomendación mínima de 2 vCPU/4 GB. La máquina cumple capacidad nominal, pero falta comprobar su ejecución real. No exige instalar Ubuntu para trabajar: Finch gestiona su propia distribución/VM. [Finch en Windows](https://runfinch.com/docs/managing-finch/windows/installation/).

| Alternativa | Evaluación para este equipo |
| --- | --- |
| Reutilizar Docker/Finch existentes | Primera preferencia, agotada en las ubicaciones y registros inspeccionados. Si el usuario aporta una instalación portable, reevaluar antes de instalar. |
| Finch + WSL 2 | Recomendación: runtime soportado, proyecto abierto con [licencia Apache-2.0](https://github.com/runfinch/finch/blob/main/LICENSE), sin suscripción de runtime; no instalar simultáneamente Docker Desktop. |
| Docker Desktop + WSL 2 | Contingencia oficialmente soportada. Windows Home permite contenedores Linux; su licencia comercial tiene condiciones. Elegirlo requeriría aprobar otra instalación y fijar su versión/checksum, sin instalar ambos para probar lo mismo. [Docker Windows](https://docs.docker.com/desktop/setup/install/windows-install/). |
| Docker Engine dentro de una distribución adicional | Añade distribución, daemon, mantenimiento y conectividad desde Windows; no es el camino mínimo documentado para este preflight. |
| PostgreSQL nativo / Podman / backend compuesto manualmente | No sustituyen la comprobación del runtime oficial de Amplify. No se proponen para resolver este bloqueo. |
| Preview cloud | Fuera de autorización; no es contingencia automática de costo cero. |

No instalar PostgreSQL, pgAdmin, un segundo auth, CDK, Prisma/Drizzle, Vitest/Playwright ni herramientas UI para esta PoC. Los comandos SQL locales usan el cliente del contenedor. La ruta Finch evita depender de una licencia paga de runtime; no cambia la licencia de Vitácora.

### 3.2 Puertas de salida

| ID | Bloqueo o incertidumbre | Prioridad / relación | Condición para avanzar |
| --- | --- | --- | --- |
| B-01 | WSL/VMP deshabilitados, sin runtime detectado | Bloqueante; RISK-01 | Autorización A, instalación/habilitación, reinicio coordinado, `finch info` correcto. |
| B-02 | Node instalado anterior a actualizaciones de seguridad de su rama | Alto antes de instalar/ejecutar | Actualizar la instalación existente a 24.24.0, con npm incluido; autorización A. |
| B-03 | Fijación de imagen requiere comprobación de revocación | Bloqueante para reproducción estricta | Autorizar lectura Signer con perfil existente y comprobar permiso efectivo, sin crear IAM ni omitir firma. |
| B-04 | Parches internos de PostgreSQL/Better Auth y revisión de Data API no publicados en metadatos consultados | Pendiente antes de declarar ficha completa | Registrar imagen verificada y versiones que el runtime exponga; no inferir versiones del servidor a partir del SDK. |
| B-05 | No existe lockfile ni build/arranque probado | Bloqueante para declarar PoC superada | Autorización B, revisión de scripts/lock, instalación y ejecución controladas. |
| B-06 | RAM libre ajustada y montaje D: → WSL sin prueba | Medio, primera ejecución | Medir RAM/arranque/I/O, verificar montaje de una ruta del fixture. No trasladar el proyecto ni editar configuración global automáticamente. |

B-03 no demuestra un permiso denegado: todavía no se comprobó. RISK-02 sigue vigente para cloud; RISK-03/04 no se cierran con metadatos. RISK-10/MCP no bloquea CLI local. Evitar consumir la reserva del hackathon con instalaciones paralelas: si el runtime no queda utilizable en una sesión de preparación propuesta de 1–2 horas, detener, informar la causa y revisar contingencia humana.

## 4. Matriz de versiones exactas y compatibilidad

### 4.1 Propuesta congelada para el fixture

Versiones consultadas el 16 de diciembre; **no instaladas ni probadas juntas**. Las selecciones corresponden a releases estables, no a dist-tags utilizados en comandos de instalación. Las dependencias transitivas solo quedarán completamente congeladas cuando exista un `package-lock.json` revisado y su SHA-256.

| Componente | Versión propuesta / estado | Justificación y fuente |
| --- | --- | --- |
| Git | `2.52.0.windows.1`, reutilizar | Observado; suficiente para inspección y hashes. No crear commit para identificar el fixture. |
| AWS CLI / Amplify CLI | `2.43.2`, reutilizar | Ayuda local y grupos verificados. No actualizar automáticamente a la versión que muestre el sitio de referencia. |
| AWS Amplify plataforma | **Gen 3**, no semver de una librería | Local: imagen `1.2.1` y digest de §4.2. Nube: servicio administrado no validado aquí. No instalar `aws-amplify` de Gen 2 por confusión de nombres. |
| Node.js | **`24.24.0`**, pendiente de actualizar; observado `24.14.0` | Mantener rama 24 LTS, alineada con el runtime mayor descrito por la skill; incluye correcciones de seguridad. [Release oficial](https://nodejs.org/en/blog/release/v24.24.0), [índice oficial](https://nodejs.org/dist/index.json). |
| npm | **`11.21.3`**, incluido con Node seleccionado; observado `11.9.0` | Evitar actualización global independiente; engines `^20.17.0 || >=22.9.0`. [Metadatos](https://registry.npmjs.org/npm/11.21.3). |
| Next.js | **`16.5.2`** | Node >=20.9; peers React 18/19. Compatible por rango declarado con adaptador elegido. [Metadatos exactos](https://registry.npmjs.org/next/16.5.2). |
| React / React DOM | **`19.3.1` / `19.3.1`** | DOM exige React `^19.3.1`; pareja idéntica. [React](https://registry.npmjs.org/react/19.3.1), [React DOM](https://registry.npmjs.org/react-dom/19.3.1). |
| TypeScript | **`5.9.3`** | Next documenta mínimo 5.1; evita añadir el cambio mayor al compilador 7 observado como latest. No es una afirmación de soporte indefinido de 5.9. [Paquete](https://registry.npmjs.org/typescript/5.9.3), [Next instalación](https://nextjs.org/docs/app/getting-started/installation). |
| Tipos Node / React / DOM | **`24.19.5` / `19.3.4` / `19.3.0`** | Tipos Node de rama 24, no latest 26; tipos React/DOM compatibles por peers. [Node](https://registry.npmjs.org/@types%2fnode/24.19.5), [React](https://registry.npmjs.org/@types%2freact/19.3.4), [DOM](https://registry.npmjs.org/@types%2freact-dom/19.3.0). |
| Backend client | **`@aws-amplifygen3/backend-client-js@1.0.0`** | Node >=22.12; fija auth-js y postgrest-js 1.0.0. Dependencia directa propuesta. [Metadatos](https://registry.npmjs.org/@aws-amplifygen3%2fbackend-client-js/1.0.0). |
| Auth SDK | **`@aws-amplifygen3/auth-js@1.0.0`** | Transitiva; Node >=22.12 y React >=18; fija Better Auth cliente 1.7.7. [Metadatos](https://registry.npmjs.org/@aws-amplifygen3%2fauth-js/1.0.0). |
| Better Auth cliente | **`1.7.7`**, transitiva del SDK | No añadir servidor Better Auth propio ni forzar latest 1.7.30. Este pin no revela el parche del auth administrado. [Metadatos exactos](https://registry.npmjs.org/better-auth/1.7.7). |
| Data API SDK | **`@aws-amplifygen3/postgrest-js@1.0.0`** | Transitiva; fija `@supabase/postgrest-js@2.111.0`; Node >=22. [AWS SDK](https://registry.npmjs.org/@aws-amplifygen3%2fpostgrest-js/1.0.0), [dependencia](https://registry.npmjs.org/@supabase%2fpostgrest-js/2.111.0). |
| SQL connector | **`@aws-amplifygen3/db-js@1.0.0`** | Directa; Node >=22.12, conecta el mismo código al backend local bajo local run. [Metadatos](https://registry.npmjs.org/@aws-amplifygen3%2fdb-js/1.0.0). |
| Driver SQL / tipos | **`pg@8.23.1` / `@types/pg@8.23.1`** | Driver JS, sin pg-native ni ORM. Comprobar NUMERIC como string, sin registrar parser a Number. [pg](https://registry.npmjs.org/pg/8.23.1), [tipos](https://registry.npmjs.org/@types%2fpg/8.23.1). |
| Decimal exacto | **`decimal.js@10.6.0`** | Sin dependencias; sumas/restas desde strings. No fija una política de redondeo del producto. [Metadatos](https://registry.npmjs.org/decimal.js/10.6.0). |
| Adaptador Next.js | **`@aws-amplifygen3/adapter-nextjs@1.1.0`**, reservado para futura subfase cloud | Peer Next `>=15.5.15 <16 || >=16.2.0`, Node >=22. No necesario para local run; no instalar en POC-01B local. [Metadatos](https://registry.npmjs.org/@aws-amplifygen3%2fadapter-nextjs/1.1.0). |
| PostgreSQL | **17, parche PENDIENTE; distribución exacta fijada por imagen 1.2.1/digest** | [AWS documenta PostgreSQL 17 local y cloud](https://docs.aws.amazon.com/amplify/latest/userguide/backend-postgres.html). No elegir un parche upstream arbitrario ni instalar PostgreSQL separado. Registrar `version()`/`server_version_num` al arrancar; las etiquetas/config consultadas no exponen el parche. |
| Better Auth servidor | **Parche PENDIENTE; distribución fijada por la misma imagen** | Administrado por AWS; no asumir que coincide con 1.7.7 cliente. Registrar versión si existe interfaz soportada; de no existir, documentar que el digest es la unidad reproducible disponible. [Backend AWS](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-backend.html). |
| Data API servidor | **Integrada en imagen 1.2.1/digest; semver independiente no expuesto** | API compatible con PostgREST, no prueba de que corra un servidor upstream con la versión de su librería cliente. Ruta `/rest`, sin `/v1`. [Data API](https://docs.aws.amazon.com/amplify/latest/userguide/backend-data-api.html). |
| Runtime | **Finch `1.19.0`**, pendiente de instalar | Release estable y MSI publicados en [repositorio oficial](https://github.com/runfinch/finch/releases/tag/v1.19.0). containerd/nerdctl incluidos se inventariarán con Finch; no instalarlos aparte. |
| WSL | **Paquete `3.0.5.0` x64 / release `3.0.5`**, motor WSL **2** | La versión del paquete no convierte las distribuciones en WSL 3. [Release Microsoft](https://github.com/microsoft/WSL/releases/tag/3.0.5). Kernel y distribución Finch efectivos se registrarán después. |

La intersección declarada admite Node 24, Next 16.5.2 y React 19.3.1. Esto verifica engines/peers consultados, no compatibilidad de runtime, SSR, sesiones ni ausencia de vulnerabilidades. El lock futuro debe identificar también transitivas Smithy/AWS SDK y binarios opcionales; no agregar SDK Bedrock/S3 ni un firmador separado si los conectores oficiales cubren el experimento. Revalidar avisos de seguridad al autorizar B; si obligan a cambiar un pin, actualizar la ficha antes de medir.

### 4.2 Imagen local: evidencia más precisa disponible

Lectura HTTPS de solo manifiestos y config pública; **no se descargaron capas ni se verificó la firma de la imagen con la CLI**. `current` indicaba release `1.2.1`. La referencia explícita `1.2.1` respondió con índice OCI/Docker; se calculó SHA-256 de sus bytes originales y se comprobó el manifiesto amd64 por su propio digest:

| Referencia | Identidad observada |
| --- | --- |
| Repositorio público oficial, obtenido de ayuda CLI | `public.ecr.aws/k2e6k2x7/local` |
| Índice de release `1.2.1` | `sha256:760a68b281f797d8b518916d68cfd2ca5e664f8bb1f0aa50ecfbd3a037a15f72` |
| Manifiesto Linux/amd64 | `sha256:32f1aeb906279956e610cf5bc34589976c41919a0557da20cc4a2b49badaba66` |
| Config amd64, 7430 bytes declarados | `sha256:b25417760ec1dfacf1070c553474e40e10828e8ab5f4276d6176e7dd13823f2c` |

La config declara Linux/amd64, sin etiquetas ni variables que expongan parches de PostgreSQL/Better Auth. Las identidades anteriores son públicas de artefacto, no identificadores de cuenta. Fuente de datos: [registro público, manifiesto 1.2.1](https://public.ecr.aws/v2/k2e6k2x7/local/manifests/1.2.1); puede requerir token anónimo temporal del registro, que no se conserva ni publica.

La ayuda efectiva y la [referencia local run](https://docs.aws.amazon.com/cli/latest/reference/amplifygen3/local/run.html) documentan que `--image-version 1.2.1` exige confirmación de no revocación mediante AWS Signer con credenciales. B deberá comprobar `signer:GetRevocationStatus` con el perfil existente, sin cambios IAM. Un hash calculado no sustituye firma/revocación. Si falla, detener la ejecución reproducible: proponer bootstrap con current y limitación explícita para aprobación, sin quitar firmas ni presentar current como pin. No hay autorización para esa alternativa hoy.

**Congelación parcial honesta:** versiones npm concretas y artefacto backend identificados; faltan lock/integridades transitivas, verificación de firma/revocación y versiones internas observables. No afirmar ficha completa ni PoC reproducida antes de resolverlo o aceptar expresamente la identificación por digest para componentes no expuestos.

## 5. Diseño y ubicación del fixture — PROPUESTO, no creado

Destino exclusivo: `D:/Vitacora/.private/poc-01b/fixture`. La carpeta no existe en la inspección. Nombre local propuesto: `vitacora-poc01b`. El `.gitignore` existente excluye `.private/`; se comprobó la exclusión de las rutas previstas para estado local y secretos. No hace falta cambiarlo ni crear un worktree. La reproducción se identificará con hashes del árbol revisado y del lockfile, sin commit.

El fixture es un banco de pruebas mínimo Next.js + backend local, sin UI de Vitácora, onboarding de producto, tarjetas, IA, PWA ni motor financiero. Todo dato es sintético. No comparte configuración, volúmenes, credenciales ni migraciones con otra carpeta. No copiar `amplify.local.json` de otro proyecto: la identidad de stack incluye nombre y hash del destino.

| Archivos previstos dentro de fixture/ | Finalidad |
| --- | --- |
| `README.md`, `package.json`, `package-lock.json`, `.gitignore` | Pasos revisados, versiones exactas, scripts y exclusiones propias si se copia el fixture fuera del repositorio. |
| `tsconfig.json`, `next-env.d.ts`, `next.config.ts` | App Router/TypeScript; sin características de caché experimentales, fuentes remotas ni dependencias visuales. |
| `app/layout.tsx`, `app/page.tsx`, `app/api/poc/health/route.ts`, `app/api/poc/values/route.ts` | Pantalla técnica mínima y rutas exclusivas de salud/transporte sintético, en runtime Node y sin caché de resultados. No API de producto. |
| `lib/poc-db.ts`, `lib/poc-decimal.ts` | Conector oficial db-js + pg, solo servidor; operaciones exactas acotadas desde strings. No duplicar un motor de dominio. |
| `amplify.jsonc` | Generado mediante local init después de existir app/package.json; revisar bloques/backend/scripts antes de instalar. Sin cloud create ni deploy. |
| `migrations/<UTC14>_poc01_values.sql` | Tabla técnica, grants/RLS y superficies de texto necesarias. Nombre generado por CLI; no nombres 001.sql incompatibles. |
| `cases/migration-failure.template.sql` | Plantilla inválida fuera de migrations para que no se aplique accidentalmente al primer run. |
| `checks/versions.sql`, `checks/migration-state.sql` | Lecturas de versión/estado, sin secretos ni cambios de esquema fuera de migraciones. |
| `oracles/vf01.expected.json`, `oracles/README.md`, `tests/*.test.mjs` | Diez entradas/esperados literales, procedencia independiente y pruebas con node:test/fetch/assert; sin framework adicional de pruebas. |
| `amplify.local.json`, `.secrets/`, `.env.local` si fuera imprescindible para tests | Estado y credenciales sintéticas locales excluidos; no imprimir URI/password ni usar DATABASE_URL para código de app. Preferir variables inyectadas por local run. |
| `evidence/raw/`, `evidence/sanitized/`, `evidence/manifest.json` | Resultados reales futuros, versiones/hashes, ciclos, discrepancias y costo. Todo privado aquí; publicar solo resumen saneado mediante etapa autorizada. |

### 5.1 Conexiones y límites de seguridad del experimento

SQL de servidor: `createDatabaseConnector().pgConfig()` y pg; el conector obtiene la conexión local bajo `local run`. No incrustar credenciales en rutas cliente. El acceso administrativo omite RLS: solo se usa para fixture/comprobación, no demuestra autorización del producto. No se implementa autenticación propia.

Para el recorrido Data API se prevé una única identidad sintética A, creada con mecanismos locales de la plataforma y correo capturado en Mailpit si procede. Es bootstrap técnico del transporte; no aceptación de POC-02. Tabla `public.poc01_values` con identificador de caso, `owner_id` text, moneda sintética HNL/USD e importe NUMERIC **sin typmod** para no convertir NUMERIC(20,2) en esquema aprobado. No evaluar conversiones, signos/límites por instrumento ni redondeos pendientes.

RLS y grants explícitos desde la primera migración; no usar acceso universal, SECURITY DEFINER ni desactivar RLS para destrabar el ensayo. Probar Data API como A con sesión local mantenida en memoria. Si no es viable este bootstrap, registrar el tramo Data API como pendiente; no sustituirlo silenciosamente por una consulta administrativa.

Comparar SQL → TypeScript → ruta Next → cliente y SQL → Data API → SDK → TypeScript. Las proyecciones/RPC técnicas devolverán importe como **text**, con ejecución invoker, ownership aplicable y permisos mínimos; verificar soporte efectivo en B. Enviar cadenas a SQL parametrizado; nunca interpolar importes. Comprobar tanto JSON bruto como tipo tras deserialización: un número JSON puede perder precisión antes de que la app intente convertirlo a string. Evaluar también la respuesta NUMERIC directa como caso diagnóstico; si devuelve números, documentar que esa forma no cumple el contrato y usar/probar la proyección textual. [Tipos node-postgres](https://node-postgres.com/features/types).

## 6. Comandos previstos y aceptación

**Ningún comando de instalación, creación o ejecución de esta sección se ejecutó.** Es un procedimiento futuro con puertas humanas A/B; los comandos de versión/ayuda del diagnóstico sí se realizaron.

### 6.1 Preparación del sistema, solo tras autorización A

1. Coordinar ventana con el usuario; revisar que una actualización de Node en Program Files puede afectar otros proyectos. No cerrar programas ni reiniciar automáticamente.
2. Descargar los tres instaladores exactos de §7 a `%TEMP%/Vitacora-POC01A-installers`, verificar SHA-256 esperado y procedencia/firma disponible antes de ejecutarlos. Si hay discrepancia o bloqueo de seguridad, parar. No cambiar Defender, SmartScreen, ExecutionPolicy ni políticas de seguridad.
3. En PowerShell elevado, habilitar las características necesarias, sin reinicio automático. La ruta manual sigue los pasos de [Microsoft WSL](https://learn.microsoft.com/en-us/windows/wsl/install-manual), usando el paquete WSL moderno fijado en vez del kernel legacy de esa guía:

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
msiexec.exe /i "$env:TEMP\Vitacora-POC01A-installers\wsl.3.0.5.0.x64.msi" /passive /norestart
```

4. Comprobar cada código de salida; 3010 indica reinicio requerido. Coordinar el reinicio manual en la ventana autorizada antes de continuar. No instalar una distribución Ubuntu ni convertir distribuciones ajenas. Como alternativa simplificada documentada existe `wsl --install --no-distribution`, pero selecciona una versión móvil; no sustituye sin revisión el paquete fijado. [Opciones oficiales WSL](https://learn.microsoft.com/en-us/windows/wsl/basic-commands).
5. Tras reiniciar y verificar WSL, instalar Finch y actualizar la instalación existente de Node, evitando segundas instalaciones:

```powershell
msiexec.exe /i "$env:TEMP\Vitacora-POC01A-installers\Finch-v1.19.0.msi" /passive /norestart
msiexec.exe /i "$env:TEMP\Vitacora-POC01A-installers\node-v24.24.0-x64.msi" /passive /norestart
```

6. Abrir una terminal nueva, comprobar versiones y preparar únicamente la VM propia de Finch. `vm init` puede descargar su distribución; requiere el permiso A. Si ya existiera una VM al retomar, consultar estado antes de inicializar; no recrearla:

```powershell
wsl --version
wsl --status
wsl --list --verbose
node --version
npm.cmd --version
finch --version
finch vm status
# Solo si aún no está inicializada:
finch vm init
finch info
```

Puerta A satisfecha cuando versiones coincidan, la distribución Finch use WSL 2, `finch info` termine correctamente y no haya reinicio pendiente. Revalidar memoria, disco y puertos. No se necesita instalar Docker para verificar Finch.

No se propone editar `.wslconfig` inicialmente. Si falta memoria, presentar un cambio concreto y su impacto antes de hacerlo: ese archivo afecta a **todas** las distribuciones WSL 2, no solo Finch. [Configuración Finch/WSL](https://runfinch.com/docs/managing-finch/windows/wsl-configuration/). En Windows la máquina es la frontera de seguridad; no tratar la VM Finch como aislamiento frente al host.

### 6.2 Preparación del fixture, solo tras autorización B

Crear los archivos mínimos previstos en §5, con todas las versiones directas exactas, primero el esqueleto Next y su package.json. Se propone creación mínima revisada sin ejecutar create-next-app ni iniciar otro repositorio Git; no hacen falta paquetes UI. Luego, desde el destino exclusivo:

```powershell
Set-Location -LiteralPath 'D:\Vitacora\.private\poc-01b\fixture'
$env:AWS_AMPLIFY_CONTAINER_RUNTIME = 'finch'
$env:AWS_AMPLIFY_TELEMETRY = '0'
aws amplifygen3 local init --type fullstack --app vitacora-poc01b --skip-install
# Revisar amplify.jsonc, package.json y scripts; completar pins directos de §4.
npm.cmd install --package-lock-only --ignore-scripts
# Revisar lockfile/integridades/transitivas y registrar SHA-256 antes de instalar.
npm.cmd ci --ignore-scripts
npm.cmd run typecheck
npm.cmd run build
```

Los scripts previstos son `dev` (next dev en localhost), `build` (next build), `typecheck` (tsc --noEmit), `test:platform`, `test:vf01` y `test:migrations` (node --test sobre archivos .mjs específicos). No existen hoy. Inicializar el pool SQL de forma diferida al recibir solicitudes; el build no debe necesitar un backend activo ni consultar datos durante prerender. Si una dependencia necesita script de instalación, detenerse para revisar ese script; no reactivar scripts globalmente. No ejecutar npx con adaptador móvil ni npm install global.

Crear y completar la primera migración antes de run. La CLI genera el timestamp; no renombrar/editar archivos ya aplicados:

```powershell
aws amplifygen3 local migration create --description "poc01 values"
# Completar y revisar la migración técnica antes del primer run.
aws amplifygen3 local run --image-version 1.2.1 --port 3001 --db-port 5432 --gui-port 54323 --mail-port 8025 --profile vitacora --region us-east-2
```

Este run queda condicionado a B-03 y a la autorización de comprobar revocación; no se ejecuta una consulta Signer en A. Si un puerto fijado está ocupado, fallar e informar en vez de matar procesos. Mantener firma/TLS; comparar imagen realmente ejecutada con §4.2. Las variables anteriores son solo del proceso de la sesión futura y se restaurarán al terminar; no usar setx ni cambiar variables globales.

En otra terminal del mismo fixture, con runtime Finch seleccionado:

```powershell
$env:AWS_AMPLIFY_CONTAINER_RUNTIME = 'finch'
aws amplifygen3 local status --output text --query data.endpoint
aws amplifygen3 local db query --file checks/versions.sql --output json
aws amplifygen3 local migration list
npm.cmd run test:platform
npm.cmd run test:vf01
aws amplifygen3 local stop
```

Tomar URLs/puertos del estado efectivo; los números del preflight son objetivos locales, no URLs operativas o públicas. Repetir run/stop y comprobación del mismo conjunto **tres ciclos completos**, sin reset ni reseed entre ciclos. En Windows, si stop no termina el frontend y muestra un comando para su PID, comprobar que es el proceso iniciado por esta PoC antes de usarlo; nunca terminar procesos node genéricos.

### 6.3 VF-01, persistencia y migraciones — aceptación propuesta

Corpus mínimo de importes **como strings**, sin datos reales: `0.00`, `0.01`, `0.10`, `0.20`, `0.30`, `1.00`, `200.00`, `800.00`, `1000.00`, `9007199254740993.01`. El último detecta pérdida por conversión a Number. No supone aprobación de límites del producto.

Oráculos: esperados literales independientes procedentes de [TESTING](../TESTING.md), O-01 `0.30` y O-02 `200.00`; comprobar adicionalmente con centésimas BigInt en un módulo de oráculo separado, sin reutilizar decimal.js ni el código de la ruta probada. PostgreSQL NUMERIC, decimal.js y BigInt deben coincidir. El oráculo no se genera desde la salida del sistema ni usa Number. Se prueban sumas/restas sintéticas, sin implementar gastos o cuentas de Vitácora. La exactitud de NUMERIC está [documentada por PostgreSQL](https://www.postgresql.org/docs/17/datatype-numeric.html); su transporte debe medirse aquí.

| Gate | Aceptación necesaria para la futura subfase local |
| --- | --- |
| L-01 / CA-POC-01-01 | Versiones reales, lockfile, hashes, imagen/firma y runtime registrados; typecheck/build y arranque correctos, endpoints solo loopback. Verificar acceso al fixture D: desde el runtime. |
| L-02 / persistencia | Tabla con diez casos permanece tras tres ciclos stop/run; comparar IDs, monedas, importes textuales y hash del conjunto ordenado. Ningún reseed oculta una pérdida. |
| L-03 / VF-01, CA-POC-01-03 | Cero discrepancias para diez valores en SQL/pg/TypeScript/API Next y Data API/SDK; importes tipo string antes y después de JSON; O-01/O-02 exactos en tres implementaciones independientes. Registrar rutas no verificadas como pendientes. |
| L-04 / CA-POC-01-05 | Migración de fallo incluye primero un efecto marcador y luego un error deliberado, sin COMMIT interno. Cero efecto parcial del archivo fallido; migraciones anteriores y diez filas conservadas; la fallida no figura aplicada, posteriores no se ejecutan. |
| L-05 / recuperación | Corregir exclusivamente el archivo nunca aplicado y ejecutar apply de nuevo; éxito y checksum registrado; una segunda aplicación no produce cambios. No editar la migración inicial aplicada ni usar reset/destroy como recuperación. |
| L-06 / CA-POC-01-04 local | Evidencia saneada, sin URI de conexión, secretos o tokens; costo local separado del cloud. Ninguna inferencia, recurso o despliegue. |

Procedimiento de fallo: tras pasar estado inicial, `aws amplifygen3 local migration create --description "poc01 controlled failure"`; completar ese archivo con el caso revisado de cases/; `aws amplifygen3 local migration apply` debe fallar; guardar código/SQLSTATE saneado y comprobar estado con checks/migration-state.sql; reparar el archivo pendiente, volver a apply y ejecutar `npm.cmd run test:migrations`. No ejecutar loops de recuperación ilimitados: un fallo intencionado y un intento corregido; nuevos problemas requieren diagnóstico.

El rollback es **por archivo**; no se espera revertir migraciones anteriores ya confirmadas. No hay down migrations automáticas. El test debe demostrar ese límite, no dar por hecho rollback de todo el lote. CA-POC-01-02 cloud queda **NO EJECUTADO** aunque todos los gates locales pasen; VF-02 a VF-06, aislamiento A/B y arquitectura transaccional siguen en POC-02.

### 6.4 Limpieza futura

Normal: local stop, conservando volumen y evidencia. Limpieza definitiva, solo tras autorización específica del conjunto revisado: mostrar la previsualización no interactiva de local destroy, validar que nombre/hash/ruta sean de este fixture y ejecutar `aws amplifygen3 local destroy --yes` desde su directorio únicamente si se aprueba. Confirmar los recursos removidos antes de eliminar archivos.

Antes de borrar el directorio, resolver su ruta absoluta y exigir que sea exactamente `D:\Vitacora\.private\poc-01b\fixture`, sin junctions/reparse points ni salida del prefijo previsto. Conservar/exportar evidencia saneada y hashes. No borrar `.private` completa, originales SDD-02B, VM Finch global, otras distribuciones, volúmenes ajenos ni usar system prune. Este informe no autoriza borrado ni desinstalar el runtime compartido. Por ahora no existe nada del fixture que limpiar.

## 7. Autorizaciones necesarias y artefactos exactos

**A — Preparación del equipo:** habilitar WSL/VMP, instalar WSL y Finch fijados, preparar su VM, actualizar Node existente con npm incluido, abrir nueva terminal y coordinar reinicio manual. Afecta Windows y la instalación compartida Node; requiere aprobación previa según la restricción expresa de POC-01A. No requiere cambiar BIOS, Hyper-V completo ni seguridad de Windows. Si el sistema rechaza la ruta, informar sin ampliar permisos/cambios automáticamente.

**B — POC-01B local:** crear el fixture revisado, resolver lockfile, instalar dependencias exactas, descargar/verificar imágenes, comprobar revocación Signer con perfil existente sin crear recursos, arrancar, crear datos sintéticos y ejecutar los gates. A no implica B. Sin aprobación B no se ejecuta local init aunque pueda escribir archivos sin runtime.

**C — Acciones posteriores separadas:** destroy/reset/borrado local; cualquier cloud, cambio IAM, recurso, inferencia o despliegue. No se solicitan ni ejecutan como consecuencia automática de este informe.

| Instalador propuesto | Descarga oficial exacta | SHA-256 publicado consultado, binario no descargado |
| --- | --- | --- |
| WSL x64 3.0.5.0 | [wsl.3.0.5.0.x64.msi](https://github.com/microsoft/WSL/releases/download/3.0.5/wsl.3.0.5.0.x64.msi) | `2313efc5873e3f8552f42e77f950fabd913c0289078fa89d2100f3421a525eaa` |
| Finch 1.19.0 | [Finch-v1.19.0.msi](https://github.com/runfinch/finch/releases/download/v1.19.0/Finch-v1.19.0.msi) | `8a7987fbad5015a56c7d20a837af869f76bc2aa2f57d7f6fc621a043948b473e` |
| Node 24.24.0 x64 | [node-v24.24.0-x64.msi](https://nodejs.org/dist/v24.24.0/node-v24.24.0-x64.msi) | `50f26ad6f4edf20c2e85800d344addc9c8173b174c2920cb926d4514282622c6` |

Fuentes de checksums: campo digest de assets de las releases oficiales [WSL](https://api.github.com/repos/microsoft/WSL/releases/tags/3.0.5) y [Finch](https://api.github.com/repos/runfinch/finch/releases/tags/v1.19.0); [SHASUMS256 Node](https://nodejs.org/dist/v24.24.0/SHASUMS256.txt). Tras descargar en la etapa autorizada, `Get-FileHash -Algorithm SHA256 -LiteralPath <ruta-del-instalador>` debe coincidir. No se afirma haber verificado la firma Authenticode ni hashes de binarios que no se descargaron.

## 8. Costos previstos

| Actividad | Estimación / observado | Condición |
| --- | --- | --- |
| Diagnóstico POC-01A, documentación y metadatos públicos | **USD 0 de operaciones AWS facturables iniciadas** | No se consultó la factura; no equivale al saldo de la cuenta. |
| WSL, Finch, actualización Node, paquetes públicos | **USD 0 de licencias/suscripciones previstas** | Usa equipo/conexión existentes. Electricidad, ancho de banda o cuotas del proveedor de Internet no medidos. |
| Backend/DB/auth local del fixture | **USD 0 de infraestructura AWS previstos** | Ejecutado en el equipo, sin cloud create ni deploy; [AWS desarrollo local](https://docs.aws.amazon.com/amplify/latest/userguide/backend-local.html). |
| Lectura de revocación Signer para pin | **USD 0 adicional previsto; no ejecutada** | AWS documenta [Signer sin cargo adicional para contenedores](https://docs.aws.amazon.com/signer/latest/developerguide/Welcome.html). Comprobar el permiso efectivo en B; sin jobs de firma, perfiles nuevos ni servicios auxiliares. |
| Preview, S3, Bedrock, bases cloud, inferencias | No autorizadas, sin estimación de gratuidad | Requieren cotización/autorización separadas. No usar el máximo USD 10 como permiso implícito. |

No se instalaron alertas ni herramientas de costo y no se autoriza ninguna suscripción. Un fallo local no habilita migrar a un servicio facturable.

## 9. Evidencia de utilización de AWS Agent Toolkit

Evidencia real de esta sesión, obtenida sin instalar/actualizar skills ni ejecutar scripts del Toolkit:

| Acción ejecutada | Resultado observado / aplicación al informe |
| --- | --- |
| `aws --version` | AWS CLI 2.43.2, Windows/AMD64. |
| `aws agent-toolkit help` y ayuda de list-installed-skills/get-skill-metadata | Grupo y operaciones disponibles. get-skill-metadata se consultó solo como ayuda; no se llamó al servicio remoto de catálogo. |
| `aws agent-toolkit list-installed-skills --agent codex --no-cli-pager --output json --query "skills[?name=='aws-amplify']"` | Una entrada aws-amplify para Codex, ubicada en `.agents/skills/aws-amplify/SKILL.md`. |
| Mismo listado con `--agent universal` | Una entrada Universal para el mismo archivo compartido; no son dos instalaciones distintas. |
| Lectura de SKILL.md y referencias locales | Versión 3; distinción Gen 3/Gen 2, init después del frontend, skip-install, runtime explícito, conector SQL, migraciones por archivo y parada antes de destrucción aplicados al diseño. |
| `aws amplifygen3 local run help --no-cli-pager` | La CLI instalada documenta runtime, puertos, imagen, firma y revocación del pin. No se ejecutó run. |

Ayuda inicialmente afectada por pager `cat` no disponible. Se repitió usando `PAGER=more` y `AWS_PAGER=more` solo en el proceso PowerShell temporal, restaurando sus valores al terminar; no se modificó configuración AWS/sistema ni se instaló cat. La recuperación fue verificada por la ayuda completa. [Referencia oficial de inventario Toolkit](https://docs.aws.amazon.com/cli/latest/reference/agent-toolkit/list-installed-skills.html).

Hashes SHA-256 de los archivos efectivamente utilizados:

| Archivo relativo a la skill local | SHA-256 |
| --- | --- |
| `SKILL.md` | `14ff3d0279a0b3cd783ef6f13881cd97fbfe05a9ff7fe2bf0679a6974cfff551` |
| `references/backend-local-setup.md` | `602e39b48bea95328d9f58d4f11bf4e669ab1da1c0099d1bea0818d8ccdfce43` |
| `references/backend-local-run.md` | `8badd3a42e55a52dfafbbd8abde5a6231537d9e0a0559c6d87466d717072803f` |

También se consultaron getting-started, backend-local-commands, backend-database-local, backend-database-orm, backend-sdk-server y referencias de migraciones. La skill local fue la fuente de procedimientos y se contrastó con documentación/metadatos oficiales actualizados. Skill **v3** y plataforma **Gen 3** son identidades diferentes.

Esta evidencia acredita uso documental/técnico del Toolkit durante el preflight, no una aplicación construida o desplegada con él ni cumplimiento completo del concurso. No hay captura, inferencia, URL pública o resultado PoC inventado; conservar este informe y añadir evidencia saneada real en etapas autorizadas.

## 10. Veredicto y parada

**POC-01A completado como diagnóstico y preparación documental. POC-01B: NO LISTO PARA EJECUCIÓN INMEDIATA; avance condicionado a A y B y a resolver las puertas B-01 a B-05.** La memoria y el montaje de D: se validarán en la primera ejecución autorizada. No es necesario resolver Bedrock, Alexa, MCP ni todas las fórmulas bancarias para esta subfase local.

Ruta recomendada: aprobar A → habilitar y verificar WSL/Finch y Node → revisar/autorizar B → completar lock/ficha efectiva e imagen verificada → ejecutar fixture local y VF-01 → revisar resultados antes de POC-02 o cloud. No se cierra DEC-01/02 por aprobar este informe.

Verificación de cierre realizada: **41 archivos preexistentes sin cambios por SHA-256; único archivo añadido, este informe; 14 enlaces locales válidos; destino privado excluido y fixture inexistente**. Revisión contextual y búsqueda de patrones de claves/identificadores sin coincidencias sensibles en el informe; no es garantía universal. LICENSE conserva su hash previo. `git status` confirma el archivo nuevo sin seguimiento y ausencia de commits; `git diff --check` y `git diff --no-index --check -- NUL docs/specs/POC-01A_PREFLIGHT_REPORT.md` no detectaron errores de espacio. Git advirtió la futura normalización LF→CRLF; no se cambió su configuración. Como los documentos previos tampoco están rastreados, la preservación se verificó con hashes, no con un diff rastreado vacío.

No se instaló software/dependencias, modificó Windows/servicios/seguridad, reinició el equipo, ejecutó fixture/PoC, creó recursos AWS, realizó inferencia, despliegue, commit, push o cambio de visibilidad. **La ejecución se detiene aquí para revisión y aprobación humana.**
