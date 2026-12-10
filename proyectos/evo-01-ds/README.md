# EVO 01 DS

### Servicios conversacionales, memoria e integración con dispositivos

**Área:** software e integración de IA · **Tipo:** prototipo de servicios y clientes · **Estado:** en desarrollo

EVO 01 DS explora la combinación de conversación con modelos de lenguaje, persistencia local y clientes asociados a dispositivos. El desarrollo distingue las pruebas del servicio de software de la comprobación física del hardware.

## Problema que aborda

Un asistente conectado a distintos clientes necesita mantener contexto, reconocer dispositivos y coordinar servicios externos y almacenamiento. La integración agrega requisitos de configuración, permisos, compatibilidad y validación.

El proyecto organiza estas responsabilidades mediante servicios y contratos de comunicación.

## Objetivos

- Mantener un flujo de conversación con persistencia local.
- Separar la aplicación de los adaptadores de proveedores.
- Incorporar identificación y vinculación de dispositivos.
- Organizar contratos para herramientas e integraciones.
- Verificar el software antes de atribuir funcionamiento al conjunto físico.

## Componentes desarrollados

| Componente | Alcance |
| --- | --- |
| Conversación | Flujo de interacción y relación con proveedores de modelos |
| Memoria | Persistencia de información conversacional en SQLite |
| Servicios | API y modelos de datos para la comunicación |
| Dispositivos | Identificación, vinculación y contratos de acceso |
| Clientes | Código Flutter para un cliente de reloj |
| Herramientas | Escenarios y contratos relacionados con MCP |
| Calidad | Pruebas, verificación de tipos y revisión de estilo |

## Arquitectura general

![Arquitectura general de EVO 01 DS](../../assets/arquitectura-evo-01-ds.svg)

Los clientes se relacionan con un servicio de conversación. Este coordina persistencia, adaptadores de proveedores y contratos de herramientas.

El esquema describe las interfaces de integración. La comprobación con dispositivos y servicios externos forma parte de etapas específicas de validación.

## Tecnologías

| Área | Tecnologías |
| --- | --- |
| Servicios y modelos | Python, FastAPI y Pydantic |
| Comunicación | APIs HTTP |
| Persistencia | SQLite |
| Clientes | Flutter |
| Herramientas e integración | MCP |
| Calidad | Pruebas automatizadas, análisis de tipos y revisión de estilo |

## Aporte profesional

El desarrollo de Cristian Álamos Rojas comprende servicios de conversación, persistencia y contratos de comunicación. También aborda mecanismos para relacionar clientes y dispositivos con la aplicación.

El proyecto representa experiencia en integración de componentes y en la documentación de límites entre software, servicios y hardware.

## Estado y limitaciones

Existe desarrollo de software y evidencia interna de pruebas. La integración física completa y la validación en dispositivos continúan en desarrollo.

Una comprobación del servicio no demuestra por sí sola el funcionamiento del hardware. La compatibilidad con proveedores y servidores externos debe evaluarse en cada integración.

## Evolución prevista

- Consolidación de un entorno reproducible.
- Revisión de transporte, configuración y permisos.
- Pruebas de integración con servicios y dispositivos autorizados.
- Preparación de ejemplos con información ficticia.

## Código y ejecución

El código completo permanece privado. Las conversaciones, los identificadores, las configuraciones y las herramientas internas no forman parte del portafolio de presentación.

[Volver al portafolio](../../README.md)
