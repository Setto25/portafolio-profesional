# NeoTools

### Herramientas de consulta y cálculo neonatal para Android y Windows

**Desarrollo multiplataforma** · **Flutter y Dart** · **Persistencia local con ObjectBox**

Se desarrolló una aplicación que reúne herramientas de consulta y cálculo orientadas al trabajo neonatal. Se comparte una base de interfaz y lógica entre Android y Windows, con persistencia local para parte del contenido.

[Cómo se usa](#cómo-se-usa) · [Arquitectura y tecnologías](#arquitectura-y-tecnologías) · [Decisiones técnicas](#decisiones-técnicas) · [Validación y estado](#validación-y-estado)

## Qué problema aborda

La consulta de información y el uso de herramientas de cálculo plantean necesidades distintas. Las referencias requieren una presentación fácil de recorrer. Los cálculos requieren recibir entradas y devolver resultados de forma coherente. Se organiza cada tipo de tarea dentro de una navegación común.

## Cómo se usa

| Recorrido | Trabajo desarrollado | Qué permite observar |
| --- | --- | --- |
| Seleccionar una herramienta | Navegación entre pantallas y componentes de interfaz | Se reutiliza la estructura de la aplicación al cambiar de función |
| Consultar medicamentos | Vistas y componentes vinculados a un catálogo | Se distingue la presentación del mantenimiento del contenido |
| Usar una herramienta de cálculo | Lógica de entrada y resultado, incluidos cálculos relativos a soluciones glucosadas | Se puede comprobar la lógica por separado de la pantalla |
| Ejecutar en escritorio | Adaptaciones de ventana y arranque para Windows | Se mantiene una base común con ajustes propios de la plataforma |

De forma complementaria, se desarrollan utilidades en Python para normalizar el catálogo, registrar las fuentes y controlar las ediciones. La incorporación de ese trabajo a la aplicación requiere comprobar la integración y los permisos de uso.

## Arquitectura y tecnologías

![Arquitectura general de NeoTools](../../assets/arquitectura-neotools.svg)

| Componente | Tecnología | Qué aporta |
| --- | --- | --- |
| Vistas y navegación | Flutter y Dart | Se comparten componentes de interfaz y lógica entre los dos destinos |
| Estado de aplicación | Provider | Se relacionan las vistas, el contenido y los valores de las herramientas |
| Persistencia | ObjectBox | Se conserva información local para consulta en la aplicación |
| Adaptación de escritorio | Gestión de ventanas | Se ajusta el comportamiento al entorno Windows |

## Decisiones técnicas

- **Código compartido entre plataformas.** Se centralizan vistas y comportamiento común. Se mantienen ajustes de escritorio en los puntos que lo requieren.
- **Persistencia en el dispositivo.** Se maneja parte de la información con ObjectBox. Esto permite desarrollar recorridos locales sin incorporar un servidor como requisito de toda consulta.
- **Trazabilidad del catálogo.** Se mantienen fuentes y cambios en el trabajo de normalización. La revisión de un contenido puede seguir su procedencia antes de incorporarlo a la distribución.

## Validación y estado

Se verificó la presencia de pruebas relacionadas con cálculos de glucosados. Son comprobaciones de software. La vigencia del catálogo y la validez de las herramientas para uso asistencial requieren evaluación independiente.

Para reproducir una instalación se necesita el catálogo que importa la aplicación y la documentación del requisito de arranque específico de Windows. Una versión demostrativa puede construirse con contenido ficticio o autorizado y casos de prueba independientes.

## Aporte profesional

Se integró la experiencia neonatal con la organización del contenido, el diseño de interfaces y la programación de herramientas. El código, el catálogo y las reglas de cálculo permanecen en repositorios privados.

[Volver al portafolio](../../README.md)
