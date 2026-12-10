# NeoHec

### Plataforma de documentación, capacitación y gestión clínica

**Área:** desarrollo web aplicado a salud · **Tipo:** aplicación web · **Estado:** módulos desarrollados

NeoHec organiza documentación de trabajo, actividades de capacitación y recursos de una unidad neonatal. El proyecto conecta necesidades del equipo asistencial con el desarrollo de interfaces, servicios de servidor y persistencia de información.

Fue desarrollado en el contexto de la práctica profesional de nivel técnico de Informática en IACC.

## Problema que aborda

Los equipos clínicos utilizan protocolos, manuales, materiales de formación y otros recursos que necesitan una organización clara. La capacitación también requiere relacionar contenidos, actividades y resultados.

NeoHec aborda estas necesidades mediante una aplicación que reúne funciones de consulta, administración de contenidos y evaluación. El alcance descrito corresponde al software desarrollado; su impacto en el trabajo asistencial no se presenta como un resultado cuantificado.

## Objetivos

- Organizar contenidos y documentos de consulta.
- Facilitar actividades de capacitación y evaluación.
- Mantener información de usuarios y funciones de administración.
- Incorporar herramientas para gestionar recursos de la unidad.
- Relacionar la interfaz con una persistencia estructurada.

## Módulos desarrollados

| Módulo | Funciones verificadas |
| --- | --- |
| Documentación | Organización de protocolos, manuales, libros y plantillas |
| Recursos de formación | Gestión de materiales y contenidos audiovisuales |
| Evaluación | Cuestionarios, asignaciones, intentos y resultados |
| Usuarios | Gestión de usuarios y roles dentro de la aplicación |
| Seguimiento de actividad | Registro de eventos de acceso y navegación |
| Recursos de la unidad | Funciones de insumos, movimientos e integración de información |

El recorrido de capacitación vincula la asignación de un cuestionario con el intento y la consulta de su resultado. La biblioteca clínica organiza documentos por tipos y categorías. La gestión de recursos registra movimientos de insumos y contempla su sincronización con otro sistema. Los tres flujos comparten la aplicación y mantienen responsabilidades diferenciadas.

## Arquitectura general

![Arquitectura general de NeoHec](../../assets/arquitectura-neohec.svg)

Next.js organiza la interfaz y las funciones de servidor. Prisma relaciona la aplicación con PostgreSQL, mientras el manejo de documentos y medios utiliza almacenamiento compatible con S3.

Zustand gestiona estado de interfaz, mientras PostgreSQL conserva usuarios, relaciones y registros. Separar los archivos de sus metadatos permite administrar documentos y medios con un servicio de almacenamiento compatible con S3.

## Tecnologías

| Área | Tecnologías |
| --- | --- |
| Aplicación web | Next.js, React y TypeScript |
| Interfaz | Tailwind CSS |
| Estado de interfaz | Zustand |
| Acceso a datos | Prisma |
| Base de datos | PostgreSQL |
| Documentos y medios | Almacenamiento compatible con S3 |

## Aporte profesional

Cristian Álamos Rojas abordó el análisis de necesidades clínicas y el desarrollo de la solución informática. La experiencia neonatal permitió situar la organización de contenidos y la capacitación en su contexto de uso.

El proyecto representa trabajo en interfaces, modelado de información, integración entre componentes y documentación de una aplicación con varias áreas funcionales.

## Estado y limitaciones

La aplicación cuenta con módulos desarrollados. La preparación de una versión distribuible requiere completar la revisión de configuración, permisos, contenido institucional y condiciones de reproducción.

La presencia de usuarios y roles en el código no se presenta como una auditoría de seguridad. Tampoco se atribuyen ahorros de tiempo, mejoras de aprendizaje ni resultados clínicos medidos.

## Evolución prevista

- Preparación de una demostración con información ficticia.
- Revisión de autenticación, autorización y configuración por entorno.
- Mejora de instrucciones de instalación y mantenimiento.
- Ampliación de pruebas sobre los flujos de capacitación y gestión.

## Código y ejecución

El código, las configuraciones y los materiales institucionales se mantienen privados. Las instrucciones de instalación corresponden al repositorio de desarrollo y requieren un entorno de prueba autorizado.

[Volver al portafolio](../../README.md)
