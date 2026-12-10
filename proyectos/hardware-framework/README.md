# Hardware Framework

### Marco de desarrollo para diseñar, simular y validar prototipos conectados

**22 skills documentadas** · **Python, Flutter y MCP** · **Distribución candidata comprobada en software**

Se desarrolla un marco para preparar proyectos que integran servicios y componentes físicos. Se generan proyectos consumidores con configuración y evidencias propias. Se utilizan contratos comunes para conectar simuladores, servicios y dispositivos conforme avanza la validación.

[Cómo se usa](#cómo-se-usa) · [Catálogo de capacidades](#catálogo-de-capacidades) · [Arquitectura y tecnologías](#arquitectura-y-tecnologías) · [Validación y estado](#validación-y-estado)

## Qué problema aborda

Un prototipo conectado combina decisiones sobre placa, periféricos, software, comunicación y alimentación. Esas decisiones se comprueban en entornos distintos. Se organiza el paso desde el diseño y la simulación hasta el banco físico, de modo que cada avance quede asociado al entorno donde se verificó.

## Cómo se usa

1. **Preparar un consumidor.** Se genera un proyecto con estructura, contratos y herramientas. Su estado y evidencia se mantienen en el propio proyecto.
2. **Comparar componentes.** Se consultan perfiles y referencias, se revisan capacidades y se registran propuestas de conexión con sus fuentes.
3. **Simular la integración.** Se utiliza un cliente Flutter y servicios de prueba para recorrer interfaces y contratos en el equipo anfitrión.
4. **Comprobar capacidades.** Se ensayan integraciones con servicios controlados o simulados. Se deja evidencia del recorrido y del alcance de cada prueba.
5. **Actualizar y llevar al banco.** Se incorporan cambios del marco mediante archivos administrados. Se comprueban en el montaje los aspectos que dependen de placa, firmware y periféricos.

[EVO 01 DS](../evo-01-ds/README.md) es un proyecto consumidor que adopta capacidades del marco para organizar sus integraciones MCP.

## Catálogo de capacidades

| Área | Funciones documentadas | Ventaja práctica |
| --- | --- | --- |
| Diseño guiado | Perfiles, consulta de documentación y propuestas de conexión | Se revisan opciones y fuentes antes del montaje |
| Simulación | Backend de prueba y cliente Flutter | Se comprueban interfaces y estados en el anfitrión |
| Portabilidad | Perfiles de plataforma, esquemas e interfaces de integración | Se evalúa qué partes se pueden reutilizar en otro destino |
| Integración MCP | Registro de servidores y contratos de herramientas | Se incorporan nuevas capacidades mediante una interfaz documentada |
| Firmware y periféricos | Guías para ESP32, conectividad, audio y visualización | Se agrupan las tareas físicas con sus verificaciones correspondientes |
| Continuidad | Generación y actualización de consumidores, registro de evidencias y lecciones | Se conserva el avance propio de cada proyecto |

## Arquitectura y tecnologías

![Organización general de Hardware Framework](../../assets/arquitectura-hardware-framework.svg)

Se utiliza Python 3.13 para el núcleo y las herramientas de línea de comandos, FastAPI y Pydantic para servicios y datos estructurados, y Flutter y Dart para simulación. Se mantienen contratos para clientes e integraciones MCP. Las comprobaciones se apoyan en pytest, mypy y Ruff.

## Validación y estado

| Nivel | Evidencia registrada |
| --- | --- |
| Software en el anfitrión | La distribución 0.5.0 candidata registra **450 pruebas aprobadas**, incluidas 94 de MCP |
| Simulación y contratos | Se verificaron recorridos con dobles de servicios y proyectos de prueba |
| Banco e integraciones reales | Se mantienen pendientes verificaciones con servidores externos, USB y ESP32 según el perfil |

Se contribuyó al diseño de contratos, la automatización de proyectos consumidores y la organización de la validación por etapas. El estado descrito corresponde a la revisión local. Se mantienen los diseños, las plantillas y el código en el repositorio privado.

[Volver al portafolio](../../README.md)
