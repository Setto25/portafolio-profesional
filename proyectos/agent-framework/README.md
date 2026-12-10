# Agent Framework

### Framework en Python para crear, mantener y evaluar proyectos con agentes de IA

**Estado** · Desarrollo iterativo con 30 skills en la revisión local y 24 en la rama principal de GitHub.

Cristian Álamos Rojas desarrolla un framework que combina una plantilla distribuible, una CLI para administrarla y herramientas para medir el desempeño de los agentes. La plantilla proporciona instrucciones, contexto de proyecto y capacidades reutilizables. La CLI permite incorporar cambios a proyectos existentes y detectar archivos que el equipo modificó por su cuenta.

## Catálogo de capacidades

| Área | Ejemplos del catálogo local | Qué aporta al desarrollo |
| --- | --- | --- |
| Inicio y continuidad | Iniciar proyectos, cerrar módulos, registrar lecciones y ejecutar pruebas de extremo a extremo | Mantiene decisiones, estado y comprobaciones disponibles entre sesiones |
| Uso de contexto y diagnóstico | Optimizar contexto, diagnosticar tareas, depurar y evaluar agentes | Ayuda a localizar información pertinente y a conservar evidencia de los fallos |
| Desarrollo web | Next.js, React, TypeScript, persistencia con Prisma y flujos de autenticación | Reúne guías para desarrollar y revisar aplicaciones web |
| Aplicaciones móviles | Diseño de interfaces, estado, animaciones y rendimiento en Flutter | Cubre decisiones de interfaz y comportamiento en aplicaciones móviles |
| APIs y firmware | FastAPI, desarrollo de firmware ESP32 y diagnóstico de hardware | Ofrece guías específicas para servicios y sistemas embebidos |
| IA e integración | RAG local, ajuste fino, coordinación de agentes y desarrollo de servidores MCP | Reúne prácticas para diseñar y evaluar integraciones con modelos y herramientas |

El catálogo agrupa guías y recursos por tarea. Cada proyecto activa las capacidades que necesita. Las guías de RAG, ajuste fino y firmware orientan la implementación del proyecto consumidor.

## Optimización de contexto y consumo de tokens

La skill **Optimizar contexto** carga referencias de manera progresiva, reutiliza las lecturas vigentes y conserva un resumen de decisiones, rutas y pruebas. Cuando la tarea requiere exploración, un script de Python puede construir un índice local con coincidencias y fragmentos acotados. **Diagnosticar tarea** complementa ese mecanismo al ejecutar comprobaciones locales y organizar los fallos antes de entregar contexto al agente.

La evaluación compara variantes bajo la misma rúbrica y registra tokens, uso de herramientas y cumplimiento de la tarea. Hay adaptadores de evaluación para Gemini, Anthropic y Qwen.

| Prueba registrada con Gemini sobre un proyecto web de prueba | Referencia | Índice y herramientas de búsqueda y lectura |
| --- | ---: | ---: |
| Ejecuciones completadas | 5 de 5 | 5 de 5 |
| Tokens de entrada y salida acumulados | 900.941 | 606.283 |

La reducción fue de **32,71 % en ese escenario**. El resultado corresponde a la combinación del índice, la búsqueda y la lectura eficiente. Otras pruebas con tareas cortas registraron mayor consumo al agregar instrucciones, por lo que el framework selecciona el modo de trabajo según la necesidad de exploración.

## Arquitectura y mantenimiento

![Organización general de Agent Framework](../../assets/arquitectura-agent-framework.svg)

La CLI crea proyectos desde una plantilla y registra la versión de origen y los archivos administrados. Al actualizar, compara huellas para detectar cambios locales y permite revisar conflictos. Los validadores comprueban contratos y referencias de documentación. Una comprobación de cierre reúne el estado de la tarea, los cambios y la evidencia de las pruebas.

**Tecnologías** · Python, Git, JSON, Markdown, pruebas automatizadas y MCP. El framework incluye adaptadores de instrucciones para distintos entornos de agentes.

## Aporte profesional y estado

El trabajo de Cristian Álamos Rojas abarca el catálogo de capacidades, la automatización de creación y actualización, las comprobaciones de cierre y la evaluación de agentes. El valor del framework está en reunir prácticas repetibles de desarrollo con herramientas para comprobar qué información llega al agente y qué resultado entrega.

La revisión local y la rama de GitHub corresponden a distintos estados del desarrollo. Las plantillas y los recursos de terceros se mantienen privados mientras se verifica su procedencia y sus permisos de redistribución.

[Volver al portafolio](../../README.md)
