# Agent Framework

### Framework en Python para crear, mantener y evaluar proyectos con agentes de IA

**30 skills en la revisión local** · **Creación y actualización por CLI** · **Evaluación de calidad y consumo de tokens**

Cristian Álamos Rojas desarrolla un framework para sostener el trabajo con agentes de programación a lo largo de un proyecto. La plantilla aporta reglas, memoria operativa y un catálogo de capacidades. La CLI administra su incorporación y actualización. Los validadores comprueban contratos, documentación y pruebas, y los evaluadores comparan la calidad y el costo de diferentes formas de entregar contexto al agente.

[Flujo de trabajo](#cómo-se-usa) · [Catálogo](#catálogo-de-capacidades) · [Evaluación de tokens](#optimización-de-contexto-y-consumo-de-tokens) · [Validación y estado](#validación-y-estado)

## Qué problema resuelve

Cuando una tarea pasa a otra sesión o a otro agente, recuperar decisiones y buscar los mismos archivos consume tiempo y contexto. Cuando una plantilla evoluciona, aplicar sus cambios también puede entrar en conflicto con personalizaciones de un proyecto. El framework conserva memoria en el propio repositorio, permite elegir las skills pertinentes y registra qué archivos administra para que las actualizaciones puedan revisarse.

## Cómo se usa

1. **Preparar el proyecto.** El creador parte de una plantilla, registra su versión e incorpora las skills seleccionadas. El proyecto generado obtiene su propio repositorio Git y conserva la información necesaria para retomar el trabajo.
2. **Resolver una tarea.** Las reglas del proyecto orientan al agente. Si aparece un fallo reproducible, el diagnóstico local reúne las comprobaciones disponibles y propone archivos candidatos a partir de la evidencia.
3. **Retomar el trabajo.** El estado del proyecto conserva el avance, las decisiones y el siguiente paso. Una sesión nueva puede recuperar esa información desde archivos compartidos por los agentes.
4. **Actualizar componentes.** La herramienta compara las huellas registradas con los archivos actuales, informa qué puede actualizar y señala las personalizaciones en conflicto. Incluye modo de verificación previa y mecanismos de respaldo y reversión.
5. **Verificar el cierre.** El proyecto consumidor reúne los archivos modificados, el estado, la documentación y el resultado de las pruebas que sustentan el cambio.

Por ejemplo, un equipo que inicia una API con FastAPI puede seleccionar la guía de ese stack. Cuando incorpora una revisión posterior del framework, puede inspeccionar el plan de actualización antes de aplicar cambios a los archivos administrados.

## Arquitectura y compatibilidad

![Organización general de Agent Framework](../../assets/arquitectura-agent-framework.svg)

| Componente | Responsabilidad | Ventaja práctica |
| --- | --- | --- |
| Plantilla | Reglas compartidas, estado inicial, documentación y estructura de skills | Mantiene una base de trabajo común para los proyectos |
| CLI Python | Crea proyectos, consulta el catálogo y administra cambios en instancias existentes | Permite revisar operaciones con entradas y resultados definidos |
| Contrato de archivos | Registra la versión de origen y las huellas de los recursos administrados | Ayuda a identificar conflictos con cambios propios del consumidor |
| Memoria operativa | Mantiene el plan, el estado y el registro de cambios dentro del proyecto | Facilita la continuidad entre sesiones y herramientas |
| Validadores y evaluadores | Comprueban estructura, referencias, pruebas y calidad de las respuestas del agente | Aportan evidencia para evaluar cambios y comparar alternativas |

La integración documentada cubre **Codex, Cursor, Antigravity y Claude Code**. Comparten reglas y estado de proyecto. Claude Code utiliza adaptadores hacia las skills canónicas y Antigravity cuenta con una regla puente. Esta estructura permite mantener una sola fuente para cada skill.

## Catálogo de capacidades

El catálogo local reúne **30 skills**. Cuatro forman parte del núcleo que instala la plantilla. Las restantes se incorporan de acuerdo con el tipo de proyecto y la tarea.

| Área | Capacidades representativas | Aplicación |
| --- | --- | --- |
| Núcleo de trabajo | Cierre de módulos, pruebas de extremo a extremo, lecciones aprendidas y optimización de contexto | Integrar seguimiento, validación y continuidad |
| Diagnóstico y evaluación | Prediagnóstico local, depuración reproducible, evaluación de agentes y traspaso entre sesiones | Ubicar fallos y comprobar las acciones del agente |
| Web y comercio | Next.js App Router, React, TypeScript, Prisma, cuentas y flujos de catálogo, carrito y pedidos | Construir aplicaciones web con persistencia y flujos operativos |
| Aplicaciones móviles | Diseño, gestión de estado, animaciones y perfilado en Flutter | Desarrollar interfaces y revisar problemas de rendimiento |
| Backends y firmware | Estructura de servicios FastAPI, prácticas de seguridad de APIs, ESP32 y diagnóstico de hardware | Orientar el desarrollo de servicios y aplicaciones embebidas |
| IA e integración | RAG local, ajuste fino, coordinación de agentes y servidores MCP | Orientar la implementación de modelos, recuperación y herramientas |

El alcance de cada capacidad depende del recurso. El catálogo incluye guías de implementación y la distribución incorpora herramientas ejecutables de creación, actualización y verificación. Los proyectos de prueba sirven para comprobar integraciones específicas.

## Optimización de contexto y consumo de tokens

La skill **Optimizar contexto** reutiliza lecturas vigentes, conserva un resumen de decisiones y pruebas y carga referencias según el alcance. Cuando hace falta explorar el repositorio, una herramienta Python puede generar un índice local con rutas y fragmentos acotados. **Diagnosticar tarea** ejecuta comprobaciones disponibles y resume sus fallos. En una tarea con rutas conocidas, el flujo directo evita ese trabajo adicional.

El proyecto incluye adaptadores de evaluación para **Gemini, Anthropic y Qwen**. Los escenarios registran tokens, uso de herramientas y cumplimiento de requisitos. Algunos ensayos comparan tres variantes para estudiar por separado el índice y las instrucciones de la skill.

| Prueba registrada con Gemini en un proyecto web de prueba | Referencia | Índice y herramientas de búsqueda y lectura |
| --- | ---: | ---: |
| Ejecuciones completadas | 5 de 5 | 5 de 5 |
| Tokens de entrada y salida acumulados | 900.941 | 606.283 |
| Llamadas a herramientas por ejecución, en promedio | 16,8 | 13,8 |

La reducción fue de **32,71 % en ese escenario**, donde se evaluaron juntos el índice y las herramientas de búsqueda y lectura. Otros ensayos registraron mayor consumo al agregar instrucciones. Esa variación ayuda a decidir cuándo conviene usar el índice y qué pruebas requieren repetir la medición.

## Guía rápida

Desde la raíz de una copia autorizada del framework, con Python y Git disponibles, se puede revisar el catálogo, consultar el creador y previsualizar la actualización de un proyecto existente. La ruta del ejemplo se sustituye por la de una instancia ya creada.

~~~powershell
python scripts/catalogo_skills.py
python scripts/crear_proyecto.py --help
python scripts/actualizar_proyecto.py ./proyecto-existente --solo-verificar
~~~

## Validación y estado

| Evidencia | Qué se comprobó |
| --- | --- |
| Proyectos piloto | Una API de inventario con FastAPI y PostgreSQL y un panel Next.js que consume la API |
| Integración MCP | Un servidor de prueba con herramientas de lectura y escritura, contratos, permisos y recorrido local mediante Streamable HTTP |
| Revisión local 0.2.0-alpha.33 | El registro de desarrollo documenta el cierre aprobado y 252 casos Python descubiertos |

La rama principal de GitHub contiene **24 skills**. Las 30 corresponden a la revisión local que también se describe en esta ficha. El núcleo utiliza Python, Git, JSON y Markdown. Los escenarios de integración añaden tecnologías como Next.js, PostgreSQL, Flutter y el SDK de MCP según el caso.

El aporte de Cristian Álamos Rojas abarca el diseño de la plantilla, la CLI, los controles de actualización y cierre y los ensayos de evaluación. El manual de operación, la implementación y las skills se conservan en el repositorio de desarrollo. La redistribución de recursos de terceros requiere resolver sus atribuciones.

[Volver al portafolio](../../README.md)
