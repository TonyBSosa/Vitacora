# POC-01B.1 — Habilitación del entorno local

Fecha: **2026-12-16**, America/Tegucigalpa. Autorización: fase A aprobada, dos elevaciones UAC coordinadas, confirmación específica para Node portable y solicitud posterior de retomar tras el reinicio manual. **Preparación del runtime COMPLETADA: Finch operativo sobre WSL 2, con prueba real de contenedor correcta.** Windows fue reiniciado por el usuario. No se ejecutó el fixture financiero.

## Resultado de la reanudación tras el reinicio — estado vigente

Nuevo arranque Windows confirmado: **2026-12-16 21:43:18 -06:00**, posterior al punto de control. Ambas características siguen Enabled; hipervisor activo. CBS/RebootPending, RebootInProgress, PackagesPending y WindowsUpdate/RebootRequired están ausentes. Persiste una operación de borrado en PendingFileRenameOperations para `gamingservicesproxy_19.dll.0`, cuyo archivo ya no existe: entrada residual diagnosticada, **no eliminada del registro**. No se declara que todos los indicadores de reinicio estén vacíos ni se requiere otro reinicio por WSL en las pruebas realizadas.

### Bootstrap exclusivo de Finch y errores resueltos

El primer `finch vm init` después del reinicio devolvió **1**, todavía con `WSL_E_WSL2_NEEDED`. El diagnóstico confirmó dos problemas del bootstrap con WSL sin distribuciones: Finch intenta adjuntar el disco antes de registrar su distribución; Lima 2.1.2 falla al inspeccionar un listado WSL vacío. Esto se contrastó con el [flujo de Finch 1.19.0](https://github.com/runfinch/finch/blob/v1.19.0/cmd/finch/virtual_machine_init.go), su [montaje de disco](https://github.com/runfinch/finch/blob/v1.19.0/pkg/disk/disk_windows.go) y el [driver WSL de Lima 2.1.2](https://github.com/lima-vm/lima/blob/v2.1.2/pkg/driver/wsl2/vm_windows.go). No se instaló Ubuntu como solución.

Se completó únicamente la instancia Finch con sus componentes ya instalados:

1. Se invocó el Lima incluido con `LIMA_HOME` **solo del proceso**, apuntando a `C:/Program Files/Finch/lima/data`, `start --name=finch` y la plantilla instalada `C:/Program Files/Finch/os/finch.yaml`. Creó la configuración de la instancia, pero devolvió 1 por el listado vacío. No se editaron binarios ni plantillas del instalador.
2. Se verificó el SHA-512 del rootfs Amazon Linux incluido contra el digest de esa plantilla: **8ecd4e0605ffdc57100d5c31ffbddedf4523184cb0dad3c79daa115dcab6960734abc72c6a8dc89b02e175018770d1f64bf76f9aeaa5ce281e10a70f8cd90ee5**.
3. Se registró **solo `lima-finch`**, en el directorio de la instancia creado por Lima, mediante `wsl --import lima-finch <directorio-Finch> <rootfs-Finch-verificado> --version 2`: código **0**. No se registró ninguna distribución auxiliar ni se descargó otro sistema operativo. Esta importación manual de la propia distribución Finch es la contingencia aplicada, no un éxito del comando inicial init.
4. `finch vm start` logró arrancar WSL y provisionar servicios, pero el primer pase devolvió 1: el log identificó `usermod: user 'lima' does not exist` antes de terminar la creación del usuario. Después se comprobó `id -u lima` = 1000. Una parada mediante Finch devolvió 1; quedó documentada, sin borrar estado.
5. Se terminó **solo `lima-finch`** con `wsl --terminate lima-finch` (0), conservando sus discos, y se repitió el arranque normal `finch vm start`: **0**. Lima confirmó satisfechos los requisitos finales. `finch info` y la prueba hello-finch posteriores también terminaron con 0.

No se cambió la versión fijada de WSL/Finch, BIOS, seguridad Windows ni `.wslconfig`. Se reutilizó el disco persistente anterior. La vía de arranque normal ya funciona una vez completado este bootstrap; no se debe repetir la importación en esta instalación.

### Verificación efectiva final

| Comando / comprobación | Código | Resultado real |
| --- | --- | --- |
| `wsl --version` | 0 | **3.0.5.0**, kernel 6.18.58.1-1. |
| `wsl --status` | 0 | Predeterminado **2**, sin advertencias de virtualización anteriores. |
| `wsl --list --verbose` | 0 | Únicamente **lima-finch, Running, VERSION 2**. |
| `finch --version` | 0 | **v1.19.0**. |
| `finch vm start`, arranque limpio final | 0 | Aprovisionamiento completado; sin reset/remove. |
| `finch vm status` | 0 | **Running**. |
| `finch info` | 0 | Engine **containerd v2.2.1**, overlayfs, cgroup v2/systemd; Amazon Linux 2023.12.20260817, x86_64. |
| `finch version` | 0 | nerdctl **2.2.2**, buildctl **0.28.1**, runc **1.4.0**. |
| `finch run --rm public.ecr.aws/finch/hello-finch:latest` | 0 | **Hello from Finch!** Prueba del runtime, sin datos financieros ni código de Vitácora. |
| `finch ps -a` | 0 | Sin contenedores restantes tras la prueba. La imagen pequeña queda en caché. |
| `node --version` / `npm.cmd --version` | 0 / 0 | Global **24.14.0 / 11.9.0**, intactos. |
| Node/npm por ruta portable | 0 / 0 | **24.24.0 / 11.21.3**, intactos y sin PATH persistente. |

Digest observado de la imagen de prueba: **sha256:a71e474da9ffd6ec3f8236dbf4ef807dd54531d6f05047edaeefa758f1b1bb7e**, Linux/amd64, tamaño mostrado 1.827 MB. Se ejecutó el tag oficial y se registró su digest real; no se afirma que latest sea una referencia inmutable. No se descargó ni ejecutó el backend financiero de Amplify.

Lima avisa que ciertas opciones generales de VM no aplican al driver WSL 2. El guest reporta 20 CPU y 7.619 GiB de memoria total visible; **no son mediciones de consumo** ni límites nuevos configurados por esta tarea. Muestra host de las 22:03:28: **RAM libre 2.45 GiB**, vmmemWSL **2224.1 MiB de working set**, C: **93.90 GiB** libres, D: **871.54 GiB** libres. Antes de inicializar: 5.20 GiB de RAM y 97.35 GiB libres en C:. Son muestras con actividad concurrente; el margen de RAM para añadir Next.js debe medirse en la futura fase B. No se cerraron otras aplicaciones ni se cambiaron límites globales.

**Veredicto vigente:** runtime local preparado. La ejecución del fixture/dependencias de POC-01B sigue requiriendo autorización independiente. No están validados PostgreSQL, SDK, sesiones, aislamiento, migraciones, precisión financiera ni cloud. Finch queda Running para el siguiente paso autorizado; esta etapa termina aquí.

Las secciones siguientes conservan la evidencia de instalación y del punto de control previo; sus estados anteriores al reinicio son históricos y quedan sustituidos por los resultados de esta sección.

## Instaladores y procedencia verificados

MSI descargados únicamente desde las releases oficiales a `%TEMP%/Vitacora-POC01B1-installers`. Node se descargó después de su autorización específica como ZIP oficial, sin instalador global.

| Instalador | Bytes | SHA-256 calculado, coincide con release y POC-01A | Authenticode |
| --- | --- | --- | --- |
| [WSL 3.0.5.0 x64](https://github.com/microsoft/WSL/releases/tag/3.0.5) | 367788032 | `2313efc5873e3f8552f42e77f950fabd913c0289078fa89d2100f3421a525eaa` | Valid; Microsoft Corporation; timestamp presente. |
| [Finch 1.19.0](https://github.com/runfinch/finch/releases/tag/v1.19.0) | 245235712 | `8a7987fbad5015a56c7d20a837af869f76bc2aa2f57d7f6fc621a043948b473e` | Valid; Amazon Web Services, Inc.; timestamp presente. |

Los assets oficiales no son prerelease ni draft. La validación se realizó sobre los binarios descargados, antes de ejecutarlos; el ayudante administrativo vuelve a exigir hash, firma válida y editor esperado.

## Cambios e instalaciones realizados

| Acción | Resultado efectivo |
| --- | --- |
| Habilitar Microsoft-Windows-Subsystem-Linux | DISM con /NoRestart: **3010**, éxito con reinicio requerido. CIM final: Enabled, InstallState=1. |
| Habilitar VirtualMachinePlatform | DISM con /NoRestart: **3010**. CIM final: Enabled, InstallState=1. |
| Instalar WSL 3.0.5.0 x64 | MSI: **0**, instalación correcta; versión confirmada por registro y CLI. Kernel **6.18.58.1-1**; WSLg 1.0.79. |
| Instalar Finch 1.19.0 | MSI: **0**, instalación correcta; versión confirmada por registro y CLI. Ejecutable `C:/Program Files/Finch/bin/finch.exe`. |
| Servicios/entorno | WslService en ejecución, arranque automático. El MSI Finch añadió su bin al PATH de máquina; se refrescó únicamente el PATH del proceso de diagnóstico para recoger ese cambio. |
| Inicializar VM Finch | Completada tras el reinicio mediante el bootstrap documentado arriba; estado vigente Running. Antes del reinicio era Nonexistent. |
| Node portable de Vitácora | **24.24.0**, npm **11.21.3**, x64, ABI 137; verificados con rutas absolutas. Sin MSI, npm global, cambio de perfil o PATH persistente de Node. |

Los MSI se ejecutaron con `/qn /norestart REBOOT=ReallySuppress`; no se cerraron aplicaciones. No se cambió BIOS, VBS, Defender, SmartScreen, ExecutionPolicy ni `.wslconfig`. No se instalaron Docker Desktop ni Ubuntu.

**Efecto observado de finch info:** aunque su VM no existía, la CLI creó su directorio en `%LOCALAPPDATA%/.finch` y un disco persistente `.disks/*.vhdx` de 1346371584 bytes; al intentar adjuntarlo falló con `WSL_E_WSL2_NEEDED`. No se trata de un runtime funcionando ni de una VM registrada. Se conserva ese disco de Finch para retomar; no se borró ni recreó estado. No repetir info/init antes de completar el reinicio y revisar WSL.

## Verificaciones históricas antes del reinicio

| Comando | Código | Resultado |
| --- | --- | --- |
| `wsl --version` | 0 | **3.0.5.0**; kernel 6.18.58.1-1. |
| `wsl --status` | 0 | Predeterminado WSL 2, **pero advierte que WSL 2 no puede arrancar** y que las características aún no están activas. El código 0 no acredita salud. |
| `wsl --list --verbose` | -1 | Ninguna distribución instalada; se confirmó nuevamente después del intento de finch info. |
| `finch --version` | 0 | **v1.19.0**. |
| `finch vm status` | 0 | **Nonexistent**, también después de finch info. |
| `finch info` | 1 | Falló al adjuntar el disco: **Wsl/Service/AttachDisk/WSL_E_WSL2_NEEDED**. |
| `node --version` | 0 | Global **v24.14.0**, sin cambios. |
| `npm.cmd --version` | 0 | Global **11.9.0**, sin cambios. |
| Node/npm por ruta portable | 0 / 0 | **v24.24.0 / 11.21.3**. |

El mensaje de virtualización de WSL se observa antes del reinicio requerido por DISM; no justifica cambiar firmware. El hipervisor ya estaba activo. Tras reiniciar debe verificarse WSL de nuevo; si persiste, diagnosticar dentro del alcance aprobado, sin tocar BIOS ni seguridad.

## Recursos e indicadores históricos antes del reinicio

- Windows 11 Home x64, build 26300; hipervisor activo. No se modificó BIOS ni VBS.
- Inicialmente WSL/VMP estaban deshabilitadas; ambas quedan habilitadas, pendientes de activación completa por reinicio.
- Puertos TCP 3000, 3001, 5432, 54323, 1025 y 8025 sin listeners en la muestra.
- Al inicio no había flags CBS/Windows Update ni cambio de nombre pendiente, pero **ya existía una operación de borrado de componente Windows pendiente de reinicio** en PendingFileRenameOperations.
- Al cierre: **CBS RebootPending=true**, WindowsUpdate=false; persisten los dos valores de aquella operación de borrado. **No se cumple ausencia de reinicios pendientes.** Último arranque sigue siendo 16 dic, 09:31:01 -06:00; no hubo reinicio durante esta tarea.

| Recurso | Antes | Última muestra |
| --- | --- | --- |
| RAM utilizable | 15.73 GiB | Misma capacidad física |
| RAM libre | 3.79 GiB | **3.61 GiB**; mínimo observado intermedio 3.30 GiB |
| C: libre | 99.78 GiB | **95.33 GiB** |
| D: libre | 871.64 GiB | **871.54 GiB** |

Node portable ocupa 104503262 bytes, aproximadamente 99.7 MiB extraídos. La variación global de disco/RAM incluye actividad concurrente; no se atribuye toda al instalador. No se midió consumo de una VM o backend en ejecución porque no arrancaron. El margen de RAM sigue ajustado: medir al inicializar Finch, sin cerrar aplicaciones o modificar límites globales automáticamente.

## Node y revisión de MIO, solo lectura

Por indicación humana se consultó `git -C D:/VANGUARDIA/MIO worktree list --porcelain`: **18 worktrees existentes**. Se revisaron **54 package.json** de raíz/frontend/backend y **36 package-lock.json**. No se encontraron `.nvmrc`, `.node-version` ni pins Node en `.tool-versions` en esas tres ubicaciones. Se preservaron por SHA-256 los **90 archivos revisados**; no se instalaron dependencias ni ejecutaron scripts/tests de MIO. Sus cambios preexistentes no se tocaron.

| Configuración encontrada en los worktrees | Impacto de actualizar globalmente |
| --- | --- |
| Raíz y backend: engines.node `>=24` | Node 24.24.0 satisface el rango declarado. |
| Frontend: Angular core 21.2.16, build/CLI 21.2.14; rango Node `^20.19.0 || ^22.12.0 || >=24.0.0` | Admite 24.24.0 por metadatos. TypeScript bloqueado 5.9.3. |
| Frontend: packageManager **npm@11.9.0** | El MSI Node propuesto incluiría npm 11.21.3 y cambiaría la herramienta de los proyectos compartidos. |
| Backend: sharp 0.35.5 para Windows x64, Node >=20.9; @tokioapp/connector 0.2.2, Node >=24 | Rangos compatibles; no se comprobó funcionamiento de dependencias nativas bajo el nuevo runtime. El artefacto opcional sharp ia32 exige Node 20, pero no corresponde a este host x64. |
| Procesos activos con `C:/Program Files/nodejs/node.exe` | Reemplazar la instalación compartida añade impacto fuera de Vitácora. No se hizo. |

La compatibilidad anterior es **declarada**, no una regresión ejecutada de MIO. Ambos Node observados reportan ABI 137; eso no certifica cada módulo nativo. Se eligió la alternativa menos invasiva y el usuario la **aprobó específicamente**: Node portable solo para Vitácora, manteniendo MIO y su npm.

Destino efectivo: `D:/Vitacora/.private/toolchains/node-v24.24.0-win-x64`. No figura en PATH de máquina ni usuario. Para la futura sesión de Vitácora podrá anteponerse solo al PATH de ese proceso, restaurándolo al terminar; no hay cambio de Node global ni de los manifests de MIO.

| Artefacto Node portable | Verificación antes de ejecutarlo |
| --- | --- |
| ZIP oficial `node-v24.24.0-win-x64.zip`, 37858374 bytes | SHA-256 **97cde0e6f2bfc44422cdb37ea507ca06f257b8bd70852ee532d44684e46561fc**, coincide con SHASUMS256 oficial. Se validaron rutas del ZIP antes de extraer y no se sobrescribió destino existente. |
| `node.exe` extraído | SHA-256 **48d1892809ac34d21aed7b21b3fbf6d6a4273b34a6637215e02f2d8fcefcb38e**, coincide con `win-x64/node.exe` oficial; Authenticode **Valid**, OpenJS Foundation, timestamp presente. |
| `C:/Program Files/nodejs/node.exe` global | SHA-256 antes/después **63c259c81e5d472b5f11c8d506070130cb04a1ecf84b80377a34ed6ec9048088**; versión 24.14.0 y npm 11.9.0 conservados. |

Fuente: [Node 24.24.0 y archivos oficiales](https://nodejs.org/en/blog/release/v24.24.0), checksums leídos de `https://nodejs.org/dist/v24.24.0/SHASUMS256.txt`. La preparación portable no instala dependencias de Vitácora.

## Punto de control y reanudación

**Punto de control resuelto:** el usuario reinició manualmente y se completó la preparación de Finch. No se programó ni ejecutó un reinicio automático. Los pasos siguientes se conservan como procedimiento de reanudación utilizado; el estado vigente consta al principio.

Evidencia local persistente e ignorada bajo `.private/poc-01b1-environment/`:

- `checkpoint-EnableWindowsAndInstallWSL.json` y `checkpoint-InstallFinch.json`: ambas etapas Completed, códigos de DISM/MSI y tiempos reales.
- Logs privados DISM/MSI, `baseline.json` de los 42 archivos previos de Vitácora y `mio-config-baseline.json` de los 90 archivos revisados.
- `resume-checkpoint.json`: actualizado al cierre con estado COMPLETED, versiones y verificación final. Logs adicionales de init, bootstrap Lima, arranque inicial/limpio, info y hello-finch bajo el mismo directorio privado. Pueden contener identidad/rutas locales: no publicar sus versiones brutas. Los instaladores no se ejecutaron nuevamente.
- `prepare-windows.ps1`: ayudante administrativo utilizado, sin bypass de políticas ni órdenes de reinicio. No volver a ejecutar instalaciones ya completadas por el solo hecho de retomar.

Procedimiento que guio la reanudación autorizada, completado con la contingencia descrita arriba:

1. Confirmar un nuevo LastBootUpTime y revisar CBS/WindowsUpdate/PendingFileRenameOperations, memoria y disco. Si permanece un reinicio pendiente, diagnosticar antes de seguir.
2. En terminal nueva del usuario, ejecutar `wsl --version`, `wsl --status`, `wsl --list --verbose`, `finch --version`, `finch vm status`. No asumir salud por el código 0 de status.
3. Si WSL 2 está utilizable y Finch sigue Nonexistent, ejecutar **`finch vm init`**, exclusivamente para Finch y desde la cuenta del usuario, sin Ubuntu ni otra VM. Si el estado es Stopped, usar `finch vm start`; si ya existe y corre, reutilizarla. Conservar/revisar el disco creado, sin reset/remove automático. [Referencia Finch](https://runfinch.com/docs/cli-reference/finch_vm_init/).
4. Verificar `finch vm status`, **`finch info` con código 0 y datos reales del engine**, distribución Finch con VERSION 2 y recursos consumidos. Si aparece una nueva solicitud de elevación, coordinarla antes de continuar.
5. Reconfirmar Node global 24.14.0/npm 11.9.0 y Node portable 24.24.0/npm 11.21.3 mediante rutas absolutas. Actualizar este informe con el resultado y detenerse.

No se requieren otra aprobación del software ya autorizado ni reinstalar WSL/Finch para retomar esos pasos. **La fase del fixture/dependencias de Vitácora requiere autorización separada**; no ejecutar local init/run de Amplify, migraciones ni VF-01 como parte de esta preparación.

## Costos y límites

**USD 0 de licencias/recursos AWS utilizados por esta tarea**; no se crearon recursos ni se consultó el saldo/facturación de la cuenta. Descargas de instaladores/ZIP aproximadamente 620.7 MiB; conexión/electricidad no medidas. Se utilizó la skill aws-amplify v3 y se confirmó su presencia mediante `aws agent-toolkit list-installed-skills --agent codex`.

**Preparación del runtime para el fixture: LISTA**, con el bootstrap y el margen de memoria documentados. Falta autorizar la fase B y completar sus comprobaciones de imagen/backend y paquetes; este informe no valida conexión PostgreSQL, SDK, autenticación, aislamiento, migraciones ni precisión financiera.

Sin Docker Desktop, Ubuntu adicional, recursos AWS, despliegues, dependencias de Vitácora, fixture financiero, commits o push. Node global y archivos de MIO no se modifican.

Verificación de cierre inicial: **42 archivos preexistentes de Vitácora y 90 configuraciones/locks de MIO conservaban SHA-256**. En la reanudación se verificaron nuevamente los 90 archivos de MIO, los hashes de ambos Node y los 37 candidatos públicos antes de actualizar este informe: sin cambios. Este informe es el único documento público actualizado; herramientas, logs y checkpoints permanecen ignorados por Git. Verificar formato con git diff --check y diff --no-index --check, sin staging ni commits. Fixture inexistente; VM Finch operativa, sin contenedores de prueba restantes. No se avanza automáticamente a otra etapa.
