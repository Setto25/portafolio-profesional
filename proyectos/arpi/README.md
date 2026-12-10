# ARPI

### Asistente de Revisión y Priorización Inteligente de Interconsultas

**Prototipo de equipo** · **Next.js y FastAPI** · **RAG híbrido y canal Android**

Se desarrolló una aplicación web para apoyar la revisión y el seguimiento de interconsultas. Se combina un flujo de gestión clínica con sugerencias basadas en protocolos institucionales y servicios de comunicación con pacientes. El prototipo fue desarrollado por Lawen Labs en Claude Impact Lab – Longevidad 2026.

[Cómo se usa](#cómo-se-usa) · [Qué devuelve la revisión asistida](#qué-devuelve-la-revisión-asistida) · [Arquitectura y tecnologías](#arquitectura-y-tecnologías) · [Validación y estado](#validación-y-estado)

## Qué problema aborda

Una interconsulta puede llegar con antecedentes insuficientes. Aun después de gestionar una cita, puede quedar pendiente un examen necesario para la atención. El prototipo reúne funciones para revisar la solicitud y continuar el seguimiento con el paciente.

Se busca reducir devoluciones y evitar citas desaprovechadas cuando faltan indicaciones. La decisión clínica y la evaluación de mantener o reprogramar una cita quedan a cargo del profesional.

## Cómo se usa

1. **Registrar la interconsulta.** En la plantilla se consigna el diagnóstico o la hipótesis diagnóstica del médico, junto con sus fundamentos, los antecedentes clínicos y los exámenes ya realizados.
2. **Contrastar el caso con el protocolo.** Se compara el diagnóstico consignado y los antecedentes disponibles con los criterios de los protocolos del centro. Se señalan los datos, preguntas o exámenes que conviene revisar antes de enviar la solicitud.
3. **Revisar la propuesta de derivación.** Se presenta la especialidad y el establecimiento de destino que corresponden según los protocolos y las reglas de derivación aplicables al centro de origen. El profesional revisa la propuesta y decide cómo proceder.
4. **Dar seguimiento.** Se informa el estado al paciente y se recogen respuestas sobre indicaciones, exámenes o citas. El prototipo contempla una aplicación Android para este canal y se verificaron las rutas correspondientes de la API.

Por ejemplo, ante una cita próxima se puede consultar si el examen indicado ya fue realizado. El equipo puede considerar la respuesta al revisar la programación. La reducción de citas perdidas es un objetivo pendiente de medición.

## Qué devuelve la revisión asistida

| Área de revisión | Sugerencias basadas en los protocolos del centro |
| --- | --- |
| Anamnesis y antecedentes | Se proponen preguntas para completar la anamnesis y se señalan datos clínicos que podrían faltar para sustentar el diagnóstico anotado. |
| Exámenes para estudiar el diagnóstico | Se sugieren exámenes que el médico puede considerar solicitar según el diagnóstico consignado y los antecedentes disponibles. |
| Requisitos para cursar la interconsulta | Se identifican los requisitos de derivación que todavía están pendientes, incluidos los exámenes confirmatorios cuando el protocolo exige contar con ellos antes del envío. |
| Especialidad y centro de destino | Se sugiere la especialidad indicada para el caso y el centro de destino según el protocolo del servicio y las reglas de la red para el establecimiento de origen. |
| Preparación de la consulta con especialista | Se señalan los exámenes o resultados que conviene solicitar al paciente para que estén disponibles en la consulta, cuando el protocolo los contempla. |

Se distinguen los exámenes requeridos antes de derivar de aquellos que sirven para preparar la evaluación con el especialista. Las sugerencias se ponen a disposición del médico para su revisión. La decisión sobre el diagnóstico, los exámenes y la derivación queda a cargo del profesional clínico.

## Arquitectura y tecnologías

![Arquitectura general de ARPI](../../assets/arquitectura-arpi.svg)

| Componente | Tecnologías y alcance | Qué aporta |
| --- | --- | --- |
| Interfaz clínica | Next.js, React y TypeScript | Reúne registro, revisión y seguimiento de solicitudes |
| Servicios | Python, FastAPI y SQLAlchemy | Separa los flujos de la aplicación, la persistencia y los canales de acceso |
| Datos | SQLite en el prototipo | Conserva registros, estados y acciones de seguimiento |
| Evaluación asistida | Claude, Sentence Transformers y búsqueda híbrida | Contrasta el diagnóstico consignado con los protocolos recuperados y organiza las sugerencias de revisión |
| Seguimiento móvil | Aplicación Android y API de pacientes | Permite intercambiar avisos y respuestas sobre indicaciones |

## Cómo se fundamentan las sugerencias

Se combinan dos formas de recuperar los protocolos del centro. La búsqueda léxica permite encontrar términos y abreviaturas del dominio. La recuperación semántica ayuda cuando la consulta y el protocolo usan palabras distintas para un concepto relacionado. Los fragmentos recuperados se incorporan al contexto y se solicitan referencias para facilitar la comprobación. El centro de destino se consulta en las reglas institucionales de derivación. El prototipo está diseñado para señalar cuándo las fuentes resultan insuficientes.

En una revisión local posterior se documentó el ajuste fino del modelo de embeddings para terminología clínica. Su contribución se deberá estimar comparando la recuperación con el modelo de referencia. La respuesta del modelo de lenguaje se revisa dentro del flujo profesional.

## Validación y estado

| Área | Evidencia y siguiente paso |
| --- | --- |
| Aplicación web y API | Se verificaron módulos de interconsultas, pacientes, evaluación y auditoría en el código |
| Recuperación y seguimiento | Se verificaron los componentes de recuperación híbrida y las rutas de notificaciones y respuestas |
| Evaluación clínica | Se requiere una evaluación con casos autorizados para medir calidad, errores e impacto operativo |
| Interoperabilidad | HL7 FHIR se consideró como línea futura. NCh-ISO 13485 se consideró en la planificación |

Se contribuyó al análisis clínico, el diseño de flujos de información y el desarrollo de funciones de apoyo y seguimiento. Se conserva la atribución al equipo. El código, los protocolos y los datos se gestionan en los repositorios privados del proyecto.

[Volver al portafolio](../../README.md)
