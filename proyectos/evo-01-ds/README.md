# EVO 01 DS

### Prototipo conversacional con memoria e integración de dispositivos

**Python y FastAPI** · **Cliente Flutter para reloj** · **Integración MCP en revisión**

Se desarrolla un prototipo que conecta un servicio conversacional con modelos de lenguaje, memoria local y clientes asociados a dispositivos. Se incorporan capacidades de [Hardware Framework](../hardware-framework/README.md) para organizar la integración sin perder el estado del proyecto consumidor.

[Cómo funciona](#cómo-funciona) · [Arquitectura y tecnologías](#arquitectura-y-tecnologías) · [Decisiones técnicas](#decisiones-técnicas) · [Validación y estado](#validación-y-estado)

## Qué problema aborda

Una conversación puede comenzar en un cliente y requerir contexto, acceso a un proveedor de modelos o una herramienta externa. Para mantener el control del flujo, se necesitan responsabilidades claras para el cliente, el servicio, la memoria y la identidad del dispositivo.

Se prueban esas piezas en software antes de evaluar el recorrido completo con servicios externos y hardware. Así se puede comprobar el comportamiento del servicio y distinguir qué aspectos dependen del reloj o del montaje.

## Cómo funciona

1. **Iniciar una interacción.** Se recibe la solicitud desde un cliente de conversación. Se mantiene un cliente Flutter para el reloj.
2. **Vincular un dispositivo.** Se relaciona la identidad del cliente con su acceso al servicio mediante los mecanismos de vinculación implementados.
3. **Gestionar la conversación.** Se recupera el contexto persistido y se utiliza un adaptador para comunicarse con el proveedor del modelo.
4. **Integrar herramientas.** Se utilizan contratos MCP para representar las capacidades disponibles y comprobar las llamadas en escenarios de prueba.
5. **Revisar el recorrido.** Se comprueba por separado la respuesta del servicio, la persistencia y la integración con clientes.

## Arquitectura y tecnologías

![Arquitectura general de EVO 01 DS](../../assets/arquitectura-evo-01-ds.svg)

| Componente | Tecnologías y alcance | Qué aporta |
| --- | --- | --- |
| Servicio conversacional | Python, FastAPI, Pydantic y HTTP | Se mantienen interfaces y datos de entrada estructurados |
| Memoria | SQLite | Se conserva información conversacional entre interacciones |
| Adaptadores de modelos | Integraciones previstas para Gemini y DeepSeek | Se separa la lógica de conversación de los detalles del proveedor |
| Clientes | Flutter y código para reloj | Se puede trabajar en un canal distinto del servicio anfitrión |
| Herramientas y dispositivos | MCP y contratos de vinculación | Se delimitan las funciones de cada integración |
| Calidad | pytest, mypy y Ruff | Se comprueban comportamiento, tipos y estilo del software |

## Decisiones técnicas

La memoria, la conversación y el cliente de reloj se conservan al adoptar contratos de Hardware Framework. La integración se desarrolla en torno al servicio existente. Esto permite evolucionar las herramientas y sus interfaces con pruebas controladas antes de configurar un destino físico.

Se separan las comprobaciones con dobles de prueba de las pruebas que requieren proveedores reales. Con ello se puede repetir el recorrido local y localizar fallos en una capa antes de atribuirlos a servicios externos o al dispositivo.

## Validación y estado

| Área | Evidencia o trabajo pendiente |
| --- | --- |
| Software del anfitrión | La revisión local 24 registra **65 pruebas aprobadas**, además de comprobaciones con mypy y Ruff |
| MCP | Se comprobó el piloto en software. La conexión real con servidores externos sobre HTTPS sigue pendiente |
| Voz en reloj | Se dispone de trabajo previo. La revisión actual requiere revalidar la voz tras los últimos cambios |
| Hardware | La integración física de ESP32 y las comprobaciones por dispositivo siguen pendientes |

Se contribuyó al desarrollo de servicios, memoria y contratos de integración. Se mantienen privados el código, las conversaciones y la configuración de dispositivos.

[Volver al portafolio](../../README.md)
