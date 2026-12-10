# NeoHec

### Plataforma web para documentación, capacitación y gestión de recursos

**Aplicación desarrollada** · **Next.js, TypeScript y PostgreSQL** · **Contexto neonatal**

Se desarrolló una aplicación web para organizar documentos de trabajo, gestionar actividades de capacitación y registrar movimientos de insumos. El proyecto se realizó en el contexto de la práctica profesional de nivel técnico de Informática en IACC.

[Cómo se usa](#cómo-se-usa) · [Arquitectura y tecnologías](#arquitectura-y-tecnologías) · [Decisiones técnicas](#decisiones-técnicas) · [Validación y estado](#validación-y-estado)

## Qué problema aborda

En una unidad clínica circulan protocolos, manuales, plantillas y materiales de capacitación. Cada tipo de contenido requiere una forma de consulta y actualización, y una evaluación requiere relacionar la asignación, el intento y su resultado. Se diseñó una aplicación con recorridos específicos para esas tareas y para la gestión de recursos.

## Cómo se usa

| Recorrido | Funciones desarrolladas | Resultado del flujo |
| --- | --- | --- |
| Consultar documentación | Protocolos, biblioteca, manuales, libros, videos y plantillas | Se localiza material por tipo y categoría |
| Realizar una evaluación | Cuestionarios, asignaciones e intentos | Se registra el resultado asociado a la actividad |
| Administrar contenidos | Gestión de documentos, usuarios y roles | Se mantienen los contenidos y las funciones de administración en el mismo entorno |
| Revisar actividad | Eventos de acceso y navegación | Se dispone de registros para examinar acciones de la plataforma |
| Gestionar recursos | Insumos, movimientos y funciones de sincronización | Se da seguimiento al inventario desde el módulo correspondiente |

En un recorrido de capacitación se publica material, se asigna un cuestionario y se consulta el resultado de un intento. Esa relación permite revisar la actividad desde la asignación hasta el registro final.

## Arquitectura y tecnologías

![Arquitectura general de NeoHec](../../assets/arquitectura-neohec.svg)

| Capa | Tecnologías | Qué se resuelve |
| --- | --- | --- |
| Interfaz | Next.js, React, TypeScript y Tailwind CSS | Se organizan pantallas de consulta, administración y evaluación |
| Estado de interfaz | Zustand | Se comparte estado entre componentes que participan en un recorrido |
| Servicios | Rutas de servidor de Next.js | Se conectan las acciones de interfaz con contenidos, usuarios y recursos |
| Persistencia | Prisma y PostgreSQL | Se mantienen relaciones entre documentos, asignaciones, intentos y otros registros |
| Archivos y medios | Almacenamiento compatible con S3 | Se gestionan archivos y medios por separado de sus metadatos |

## Decisiones técnicas

- **Separación de archivos y metadatos.** Se conservan en PostgreSQL la clasificación y los vínculos entre registros. Los documentos y medios se gestionan en almacenamiento de objetos.
- **Seguimiento del aprendizaje.** Se modelan por separado los cuestionarios, su asignación y las respuestas de cada intento. Esto permite consultar resultados sin reemplazar la definición del cuestionario.
- **Integración de inventario.** Se considera un flujo de sincronización para incorporar información desde otro sistema. Las conexiones operativas se mantienen en el entorno de desarrollo.

## Validación y estado

Se verificaron en el código las pantallas y rutas de biblioteca, protocolos, cuestionarios, asignaciones, resultados, auditoría e insumos. La revisión permite describir el alcance funcional. La evaluación del impacto en tiempos, capacitación o resultados asistenciales se mantiene como trabajo posterior.

Para preparar una demostración se requiere un entorno con datos ficticios y una configuración revisada de base de datos, almacenamiento y permisos. Los documentos institucionales y la configuración operativa se mantienen en el repositorio privado.

## Aporte profesional

Se realizó el análisis de necesidades, el diseño de recorridos y el desarrollo de componentes de interfaz, servicios y datos. Se utilizó la experiencia neonatal para definir qué tipo de información necesita consultar el equipo y cómo se organiza el seguimiento de la capacitación.

[Volver al portafolio](../../README.md)
