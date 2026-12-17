# Protocolo común de preparación y evidencia de PoC

SDD-02B: **planes, no ejecución autorizada**. Este protocolo complementa las siete PoC; no es una octava PoC. Sus cantidades, latencias, tamaños de corpus y parámetros técnicos son propuestas medibles para revisión, no requisitos de producto aprobados ni resultados observados.

## Ficha de versiones y preflight obligatorio

| Componente | Observado / candidato | Qué congelar antes de ejecutar |
| --- | --- | --- |
| Git | 2.52.0.windows.1 observado por versión. | Revisión/hash del fixture y documentos probados; no crear commit sin permiso. |
| AWS CLI | 2.43.2 observado por versión. | Compatibilidad del grupo amplifygen3, perfil/región y ayuda de cada comando; no asumir permiso cloud. |
| Node / npm | 24.14.0 y 11.9.0 observados. | Versiones usadas realmente, lockfile y scripts revisados antes de instalar. |
| Framework | Next.js 16.2+ compatible candidato; TypeScript y adaptador Gen 3. | Parche exacto, adaptador/SDK y peer dependencies por seleccionar en preflight; sin usar latest como ficha reproducible. |
| Backend | PostgreSQL 17 y Better Auth administrado descritos por AWS; no corren aquí. | Versión/digest de imagen local, versión/SDK disponible y configuración real de autenticación. |
| Runtime | Docker o Finch; ninguno disponible en PATH de esta sesión. | Runtime/versión y daemon permitido; instalar/habilitar solo con autorización. |
| UI/pruebas | Stack candidato de ARCHITECTURE; Vitest/Playwright no instalados. | Paquetes exactos mínimos que use el experimento, sin instalar toda la aplicación para probar plataforma. |
| IA/canales | Modelo Bedrock, cliente MCP, dispositivo Alexa y navegador específicos PENDING. | Identificador/revisión de modelo, región/endpoint, cliente/protocolo/locale y navegador exactos. |

La ficha exacta forma parte de la evidencia antes de la primera ejecución, junto a parámetros/dataset versionados. Estos campos abiertos impiden afirmar reproducción ya demostrada, no justifican elegir tecnología final sin PoC. No hace falta resolver el modelo IA para comprobar plataforma local.

Fuentes técnicas y límites: [ARCHITECTURE](../ARCHITECTURE.md), [OPERATIONS](../OPERATIONS.md), [auditoría histórica](../SDD02_AUDIT.md). Los comandos AWS futuros se contrastan con la skill oficial y su ayuda; no se ejecutan por leer este documento.

## Procedimiento común reproducible

1. Obtener autorización de la subfase, responsable, ubicación del fixture sintético, datos/parámetros y presupuesto. No usar producción ni sobrescribir documentación.
2. Registrar versiones exactas, lockfile, scripts y hash del fixture/dataset; resolver campos que afectan el criterio de aceptación antes de medir.
3. Completar preflight local; para cloud, además permisos efectivos, precios/cuotas/créditos y estimación total con servicios auxiliares. Si falta dato económico relevante, no ejecutar.
4. Ejecutar los pasos específicos de cada plan en orden con fixture aislado; fijar número máximo de casos/reintentos y registrar fallos, no repetir indefinidamente hasta pasar.
5. Comparar resultado observado contra anotación/oráculo independiente aprobado; registrar cada caso, ambiente, fecha, versión, latencia/costo y limitación. No declarar aprobado un criterio solo porque se generó su evidencia.
6. Repetir casos deterministas según el plan; no exigir repetición idéntica del texto libre de IA. Evaluar estructura, contenido y permisos.
7. Revisar resultados y limpiar únicamente datos/recursos sintéticos de la PoC autorizados; no borrar originales privados, datos de usuario ni recursos preexistentes. Registrar recursos que sigan activos y su costo.
8. Proponer decisión o alternativa, actualizar evidencia y esperar revisión humana para avanzar. Una PoC local no valida nube y un login no valida aislamiento.

## Datos, costos y seguridad

Solo usuarios A/B ficticios y datos sintéticos; identificadores opacos sin cuentas AWS publicadas. Evidencia pública saneada; logs brutos en rutas privadas/ignoradas. Ningún secreto, token, URL firmada o factura original permanente en capturas.

Objetivo USD 0, máximo USD 10; no hay asignación de gasto por PoC ni autorización de inferencias/recursos. Estimaciones y supuestos se centralizan en [OPERATIONS](../OPERATIONS.md). Alertas USD 1/5/8 propuestas no son topes automáticos. Registrar costo real separado de estimación y de cuotas supuestas. No crear planes de pago ni ampliar alcance cloud como solución automática de un fallo local.

## Estado de aprobación de criterios

Las garantías financieras/privacidad y VF-01 a VF-06 provienen de decisiones aprobadas. Tamaños de corpus, p95, TTL, versiones concretas y detalle de métodos de prueba son **PROVISIONAL / PENDING humano** cuando fijan compromisos. El ejecutor puede completar detalles técnicos rutinarios dentro del alcance autorizado, dejando constancia; no puede cambiar reglas financieras, gasto o prioridades.
