# NeoHec

### Plataforma de gestión y capacitación para cuidados intensivos neonatales

**Aplicación desarrollada** · **Next.js, TypeScript y PostgreSQL** · **Contexto neonatal**

Se desarrolló NeoHec para una Unidad de Cuidados Intensivos Neonatales (UCIN). Se integran en una plataforma web la consulta de protocolos, la biblioteca digital, la formación del equipo, la preparación de documentos para impresión y la gestión de insumos. El proyecto se realizó en el contexto de la práctica profesional de nivel técnico de Informática en IACC.

[Propósito](#propósito) · [Funcionalidades principales](#funcionalidades-principales) · [Arquitectura y tecnologías](#arquitectura-y-tecnologías) · [Validación y estado](#validación-y-estado)

## Propósito

- **Centralizar el conocimiento clínico.** Se organizan protocolos, guías, manuales y materiales de formación en un espacio de consulta. Se busca reducir la dispersión de documentos entre correos, carpetas y fuentes informales.
- **Apoyar la inducción y la capacitación.** Se publican contenidos por categoría y tema, se asignan cuestionarios y se consultan resultados. Se establece un recorrido para quienes se incorporan a la unidad y para la formación continua.
- **Facilitar la autogestión.** Desde la plataforma se pueden administrar usuarios, categorías y contenidos según el rol asignado.
- **Agilizar tareas operativas.** Se preparan conjuntos de plantillas para imprimir y se gestionan movimientos y ajustes de stock en el módulo de insumos.

## Funcionalidades principales

| Módulo | Qué se puede hacer |
| --- | --- |
| Protocolos neonatales y biblioteca | Se consultan protocolos, documentos PDF, libros y manuales de equipos organizados por tipo y categoría. |
| Capacitación | Se presentan recursos y videos por categoría y tema para la inducción y actualización del equipo. |
| Evaluaciones | Se preparan cuestionarios, se asignan a usuarios y se consultan intentos y resultados. |
| Plantillas de documentos | Se seleccionan varias plantillas, se combinan sus páginas en un solo PDF y se abre el conjunto para imprimirlo. |
| Insumos y stock | Se consultan y registran movimientos y se gestionan ajustes de stock. Se dispone de un flujo de sincronización con el sistema de gestión de insumos del recinto. |
| Usuarios, contenidos y auditoría | Se administran cuentas y roles y se consultan registros de acceso y navegación. |

En un recorrido de capacitación se publica el material, se asigna un cuestionario y se consulta el resultado del intento. Para preparar documentación de uso habitual se seleccionan las plantillas desde la aplicación y se genera un único PDF para la impresión.

## Arquitectura y tecnologías

![Arquitectura general de NeoHec](../../assets/arquitectura-neohec.svg)

| Capa | Tecnologías | Qué se resuelve |
| --- | --- | --- |
| Interfaz | Next.js, React, TypeScript y Tailwind CSS | Se organizan pantallas de consulta, administración y evaluación |
| Estado de interfaz | Zustand | Se comparte estado entre componentes que participan en un recorrido |
| Servicios | Rutas de servidor de Next.js | Se conectan las acciones de interfaz con contenidos, usuarios y recursos |
| Persistencia | Prisma y PostgreSQL | Se mantienen relaciones entre documentos, asignaciones, intentos y otros registros |
| Archivos y medios | Almacenamiento compatible con S3 | Se gestionan archivos y medios por separado de sus metadatos |
| Impresión por lotes | pdf-lib | Se combinan las páginas de las plantillas seleccionadas en un solo archivo PDF |

## Decisiones técnicas

- **Separación de archivos y metadatos.** Se conservan en PostgreSQL la clasificación y los vínculos entre registros. Los documentos y medios se gestionan en almacenamiento de objetos.
- **Seguimiento del aprendizaje.** Se modelan por separado los cuestionarios, su asignación y las respuestas de cada intento. Esto permite consultar resultados sin reemplazar la definición del cuestionario.
- **Integración de inventario.** Se separa la recepción de información del sistema de insumos de su consulta y del registro de movimientos en la aplicación. La ejecución del flujo de sincronización depende de la configuración y del acceso a la red institucional.

## Validación y estado

Se verificaron en el código las pantallas y rutas de biblioteca, protocolos, capacitación, cuestionarios, asignaciones, resultados, auditoría e insumos. También se verificó el flujo que reúne las plantillas seleccionadas en un solo archivo. La medición del impacto en tiempos de trabajo y capacitación se mantiene como trabajo posterior.

Para preparar una demostración se requiere un entorno con datos ficticios y una configuración revisada de base de datos, almacenamiento y permisos. Los documentos institucionales y la configuración operativa se mantienen en el repositorio privado.

## Aporte profesional

Se realizó el análisis de necesidades, el diseño de recorridos y el desarrollo de componentes de interfaz, servicios y datos. Se utilizó la experiencia neonatal para definir qué tipo de información necesita consultar el equipo y cómo se organiza el seguimiento de la capacitación.

[Volver al portafolio](../../README.md)
