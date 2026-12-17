# AWS MCP — Resumen público de preparación

Actualizado en SDD-02B, 2026-12-16. Este archivo sustituye únicamente la versión pública del informe de preparación. El original se preservó íntegro en almacenamiento local excluido por `.gitignore`; sus rutas personales, identificadores y evidencias brutas no forman parte de la publicación.

## Resultado histórico

- La configuración de selección de perfil y región de operaciones se corrigió en la preparación inicial.
- El informe original registra comprobaciones satisfactorias de AWS CLI y disponibilidad de la skill `aws-amplify` v3.
- La conexión AWS MCP no llegó a inicializarse: Windows bloqueó el ejecutable del proxy mediante sus controles de integridad.
- No se desactivaron ni eludieron esas protecciones.

Son resultados históricos, no verificaciones repetidas en SDD-02B. Una sesión CLI válida no demuestra permisos para crear todos los recursos previstos ni conectividad MCP funcional.

## Pendiente

La resolución del bloqueo corresponde a una instalación o autorización compatible con la política del equipo. Reiniciar el agente por sí solo no acredita que el bloqueo esté resuelto. Debe verificarse posteriormente inicialización, descubrimiento y una operación permitida, sin publicar identidad de cuenta, credenciales o logs brutos.

El AWS MCP de desarrollo es distinto del posible servidor MCP del producto. La preparación local prioriza CLI y runtime de contenedores permitidos; no se considera AWS MCP un requisito automático de POC-01.

## Estado de SDD-02B

Solo se preparó documentación y saneamiento del repositorio. No se ejecutaron scripts de reparación, PoC, inferencias, aprovisionamiento ni despliegues. El estado técnico vigente, las autorizaciones y los límites de presupuesto se mantienen en [OPERATIONS](docs/OPERATIONS.md) y [POC-01](docs/specs/POC-01-amplify.md).

Referencias: [configuración oficial AWS MCP](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html), [selección de perfiles](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/multi-account-access.html).
