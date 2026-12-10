# ARPI

### Asistente de Revisión y Priorización Inteligente de Interconsultas

**Área:** IA aplicada a la salud · **Tipo:** aplicación web y servicios · **Estado:** prototipo desarrollado en equipo

ARPI aborda la revisión y el seguimiento de interconsultas mediante una aplicación web, servicios de inteligencia artificial y un canal de comunicación con pacientes. Fue desarrollado por el equipo Lawen Labs en Claude Impact Lab – Longevidad 2026.

## Problema que aborda

Una interconsulta puede llegar con antecedentes incompletos o requerir indicaciones que todavía no se han cumplido. La revisión y el seguimiento de esa información afectan la coordinación entre pacientes, profesionales y centros de atención.

El proyecto se orienta a apoyar ese trabajo: organizar la información, facilitar la revisión y aportar antecedentes para decidir los pasos siguientes. La reducción de rechazos o de citas desaprovechadas constituye un objetivo del desarrollo, sin presentarse como un resultado medido.

## Objetivos

- Apoyar la revisión de la información necesaria para una derivación.
- Incorporar documentación institucional como referencia de las sugerencias.
- Facilitar la orientación y priorización asistida de interconsultas.
- Mantener seguimiento del estado de la solicitud y de las indicaciones del paciente.
- Conservar la evaluación y la decisión final en el profesional clínico.

## Funcionalidades del prototipo

| Función | Alcance |
| --- | --- |
| Gestión de interconsultas | Registro, consulta y revisión de información del proceso |
| Revisión asistida | Apoyo para identificar antecedentes faltantes y revisar la pertinencia de la derivación |
| Orientación de la derivación | Sugerencias sobre diagnósticos, especialidad y centro, para revisión del profesional |
| Recuperación documental | Incorporación de información de referencia institucional mediante RAG |
| Seguimiento del paciente | Consulta de estado, notificaciones y respuestas relacionadas con indicaciones y citas |
| Trazabilidad | Registro de acciones y servicios de administración del prototipo |

El contacto con pacientes se articuló mediante una aplicación Android y servicios de seguimiento. La información comunicada por el paciente, por ejemplo sobre exámenes o indicaciones pendientes, aporta antecedentes para evaluar si corresponde mantener o reprogramar una cita. El portafolio no distribuye el cliente móvil ni las integraciones.

## Arquitectura general

![Arquitectura general de ARPI](../../assets/arquitectura-arpi.svg)

La interfaz web y el canal móvil se relacionan con una API que concentra los flujos de la aplicación. La persistencia mantiene la información del prototipo y el componente de IA utiliza documentación de referencia como contexto.

La búsqueda léxica ayuda a recuperar términos y abreviaturas del dominio. La búsqueda semántica complementa esa recuperación cuando la consulta utiliza otra formulación. El prototipo incorpora fragmentos de protocolos institucionales y solicita referencias para que el profesional pueda revisar su origen. Un trabajo local posterior registró ajuste fino del modelo de embeddings para terminología clínica. Su aporte al desempeño queda pendiente de evaluación comparativa.

## Tecnologías

| Capa | Tecnologías |
| --- | --- |
| Interfaz web | Next.js, React y TypeScript |
| Servicios | Python y FastAPI |
| Persistencia | SQLAlchemy y SQLite |
| IA y recuperación | Claude, Sentence Transformers y recuperación híbrida léxica y semántica |
| Canal de pacientes | Aplicación Android y servicios de seguimiento |

## Aporte profesional

La participación de Cristian Álamos Rojas se centró en el diseño y desarrollo de flujos de información y funciones de apoyo a la revisión clínica. Su experiencia asistencial aportó contexto al análisis de necesidades, la organización de antecedentes y el seguimiento de indicaciones.

La autoría del proyecto corresponde al equipo. La presentación distingue la contribución profesional del desarrollo colectivo.

## Estado, límites y evolución

ARPI se presenta como un prototipo de software. Las sugerencias requieren revisión profesional y no sustituyen la decisión del clínico. La recuperación de documentación no garantiza por sí sola la corrección de cada respuesta.

La evaluación con casos autorizados, la revisión de permisos y una demostración controlada son pasos previstos. El prototipo carece de validación clínica documentada. La interoperabilidad HL7 FHIR se consideró como línea futura y las referencias a NCh-ISO 13485 corresponden a planificación.

## Código y ejecución

La implementación y sus instrucciones operativas se conservan en repositorios privados. Este repositorio reúne la presentación técnica; una muestra ejecutable requiere revisión previa del contenido y de los permisos.

[Volver al portafolio](../../README.md)
