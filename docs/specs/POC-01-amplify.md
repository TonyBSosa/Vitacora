# POC-01 — Entorno, Amplify y viabilidad técnica

SDD-02B. Orden **1**. Ejecución **no ejecutada / no autorizada**. DEC-01 sigue PENDING de evidencia. Requisitos RNF-03/04, RF-03.01/09 y HACK-01/02/03. Alcance: fixture técnico sintético, no implementación funcional de Vitácora.

## Hipótesis

El stack candidato puede arrancar localmente en Windows, conservar datos exactos en PostgreSQL y desplegar un fixture público en Amplify dentro de límites verificados. La aceptación se divide en **L local** y **C cloud**; pasar L no certifica C ni toda la arquitectura.

## Versiones y dependencias

Base en [POC_PROTOCOL](POC_PROTOCOL.md): Node 24.14.0, npm 11.9.0 y AWS CLI 2.43.2 observados; Next.js 16.2+ candidato compatible, parche/adaptador/SDK exactos por congelar antes de instalar. PostgreSQL 17/Better Auth son capacidades documentadas, no observadas corriendo.

Bloqueo local real: Docker/Finch no están en PATH de esta sesión; falta habilitar un runtime permitido y demostrar daemon. No se instaló ni arrancó ninguno. AWS MCP de desarrollo no es dependencia automática. No se debe esperar a elegir Bedrock/Alexa para esta prueba.

## Procedimiento reproducible futuro

1. Aprobar subfase L, runtime, ubicación/fixture y dependencias; completar ficha exacta de versiones/scripts/lockfile y conservar documentos existentes.
2. Verificar versión/runtime y su estado permitido. Preparar una app Next mínima con versión congelada **antes** de inicializar backend; no ejecutar un scaffold sobre la raíz documental sin revisar destino/conflictos.
3. En el fixture con app existente, inicializar backend con el comando documentado **aws amplifygen3 local init --type fullstack**, sin force. Revisar cambios/configuración, scripts y dependencias antes de instalarlos; registrar versiones/digest.
4. Con runtime autorizado, usar **aws amplifygen3 local run**. Registrar URL/puertos reales; no inventarlos. Crear datos sintéticos y casos VF-01 mediante mecanismo revisado en la ejecución futura.
5. Detener con **aws amplifygen3 local stop**, iniciar otra vez y comprobar persistencia. Repetir tres ciclos; registrar exactitud y errores. Probar una migración sintética fallida: cada archivo es transaccional, no asumir rollback de archivos previos ya aplicados.
6. Comparar rutas de acceso candidatas y precisión básica; exportar la evidencia saneada. VF-02..06 se completan en POC-02.
7. **Solo con autorización cloud separada:** verificar identidad/permisos, región, plan/cuotas/precio y nombre del recurso de prueba; comprobar que no reemplaza una app preexistente. Compilar fixture y desplegar a preview mediante CLI documentada, tomar URL de salida y validar acceso/persistencia/uso Toolkit.
8. Registrar costo, resultado L/C independiente y alternativas. No conectar despliegues automáticos de Git ni publicar el repositorio por esta prueba.

Los comandos son pasos documentados futuros, no ejecutados. Ayuda/versiones efectivas se revisan antes de usarlos; fuente: [desarrollo local](https://docs.aws.amazon.com/amplify/latest/userguide/backend-local.html) y skill aws-amplify.

## Datos sintéticos y aceptación medible

Valores O-01/O-02 y cadenas grandes dentro del límite aprobado en [TESTING](../TESTING.md); sin datos financieros reales. Los conteos de ciclos/corpus son propuestas técnicas revisables antes de ejecutar.

| ID | Criterio de salida |
| --- | --- |
| CA-POC-01-01 | Ficha completa, instalación/build/arranque reproducibles y tres ciclos local stop/run sin pérdida del fixture; registrar versión/digest y limitaciones Windows. |
| CA-POC-01-02 | C: URL real accesible desde cliente independiente en dos comprobaciones separadas; no depende de la sesión del desarrollador ni expone datos privados. L no satisface este criterio cloud. |
| CA-POC-01-03 | Persistencia y transporte exacto VF-01 sin Number; al menos 10 valores de ida/vuelta y O-01 = 0.30, O-02 = 200.00; cero discrepancias en casos probados. Escala/redondeo solo se prueban como política tras aprobación. |
| CA-POC-01-04 | L/C: recursos/plan/cuotas, permiso, costo estimado/real y evidencia de uso Toolkit separados; ningún secreto en configuración cliente o material público. No marcar C como pasado si solo se leyeron precios. |
| CA-POC-01-05 | Una migración deliberadamente inválida no deja efectos parciales dentro de ese archivo; documentar estado de migraciones previas y recuperación prevista sin reset destructivo. |

No cerrar DEC-01 por estas pruebas hasta revisar el resultado con POC-02. No exigir fórmulas bancarias completas para probar transporte exacto simple.

## Evidencia requerida

Ficha de versiones, hashes/lockfile, pasos reales, salida de build/arranque saneada, tabla de tres ciclos/10 valores y resultado esperado/observado, migración fallida, consumo/costo y URL real solo si C se autoriza/ejecuta. Actualmente **sin resultados ni URL**.

## Riesgos, costos, limpieza y alternativa

RISK-01/02/03/04. Local: estimación USD 0 de AWS, sin incluir runtime/hardware; cloud: escenario USD 0 solo con cobertura efectiva comprobada. El máximo USD 10 no asigna presupuesto ni autoriza crear recursos. Si no puede cotizarse/verificarse cuota, C no se ejecuta.

Limpieza: detener contenedores preservando volumen para repetición; reset/destroy o eliminación de app cloud solo con alcance y autorización explícitos, después de exportar evidencia sintética. No eliminar documentos/originales privados.

Alternativa ante fallo: diagnosticar runtime/adaptador dentro del entorno permitido; proponer runtime alternativo o preview cloud con sus permisos/costos para decisión humana. No instalar sistema ni crear infraestructura como workaround automático. Estado final: **plan preparado para revisión; ejecución bloqueada por runtime, autorización y congelación de versiones**.
