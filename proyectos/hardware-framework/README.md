# Hardware Framework

### Marco de desarrollo para agentes físicos y prototipos conectados

**Estado** · Distribución candidata con verificación en el equipo anfitrión. Aceptación en dispositivos físicos pendiente.

Cristian Álamos Rojas desarrolla un marco para diseñar, simular y comprobar prototipos con componentes de software y hardware. El marco genera proyectos que mantienen configuración, documentación y evidencias propias. EVO 01 DS es un proyecto consumidor que adopta capacidades de este marco.

## Capacidades

| Área | Herramientas y alcance | Ventaja práctica |
| --- | --- | --- |
| Diseño guiado | Perfiles de placas y componentes, consulta de referencias y documentación de conexiones | Permite comparar opciones y revisar el diseño antes del montaje |
| Simulación | Cliente Flutter y backend de prueba | Permite recorrer interfaces y contratos desde el equipo anfitrión |
| Portabilidad | Perfiles de plataforma, contratos e interfaces compartidas | Facilita evaluar qué componentes pueden reutilizarse en otro destino |
| Integración MCP | Registro de servidores y contratos de herramientas | Permite ampliar capacidades de un consumidor mediante interfaces versionadas |
| Mantenimiento | Generación y actualización de proyectos, registro de pruebas y lecciones | Conserva el progreso de cada consumidor al incorporar mejoras |

El catálogo documenta **22 skills**. Incluye diseño, simulación, firmware ESP32, conectividad, audio, visualización y planificación de pruebas de hardware. Las guías cubren tareas que requieren evidencias diferentes, como simulación, compilación y prueba de banco.

## Arquitectura general

![Organización general de Hardware Framework](../../assets/arquitectura-hardware-framework.svg)

El marco reúne un núcleo en Python, herramientas de línea de comandos y esquemas para datos e interfaces. El simulador y los proyectos consumidores utilizan esos contratos para interactuar con el backend. El trabajo incorpora Python 3.13, FastAPI, Pydantic, Flutter, Dart, pytest, mypy y Ruff. ESP32 forma parte de los destinos previstos para integración física.

## Evidencia y evolución

La evidencia local de la distribución **0.5.0 candidata** registra **450 pruebas aprobadas en el anfitrión**, incluidas 94 de MCP. La evidencia corresponde a pruebas de software, que incluyen servicios simulados. Los recorridos con servicios externos y las pruebas de banco de ESP32 y USB tienen verificaciones propias pendientes.

El aporte profesional incluye el diseño de contratos, la automatización de proyectos y la organización de la validación por etapas. La ficha publica una descripción del trabajo. Los diseños, las plantillas y el código se conservan en el repositorio privado.

[Volver al portafolio](../../README.md)
