# ARPI

### Asistente de Revisión y Priorización Inteligente de Interconsultas

**Prototipo de equipo** · **Next.js y FastAPI** · **RAG híbrido y canal Android**

Se desarrolló una aplicación web para apoyar la revisión y el seguimiento de interconsultas. Se combina un flujo de gestión clínica con sugerencias basadas en protocolos institucionales y servicios de comunicación con pacientes. El prototipo fue desarrollado por Lawen Labs en Claude Impact Lab – Longevidad 2026.

[Cómo se usa](#cómo-se-usa) · [Arquitectura y tecnologías](#arquitectura-y-tecnologías) · [Cómo se fundamentan las sugerencias](#cómo-se-fundamentan-las-sugerencias) · [Validación y estado](#validación-y-estado)

## Qué problema aborda

Una interconsulta puede llegar con antecedentes insuficientes. Aun después de gestionar una cita, puede quedar pendiente un examen necesario para la atención. El prototipo reúne funciones para revisar la solicitud y continuar el seguimiento con el paciente.

Se busca reducir devoluciones y evitar citas desaprovechadas cuando faltan indicaciones. La decisión clínica y la evaluación de mantener o reprogramar una cita quedan a cargo del profesional.

## Cómo se usa

1. **Registrar y consultar la interconsulta.** Se reúne la información iniciada en el flujo de derivación y se revisa el estado desde la interfaz web.
2. **Revisar antecedentes.** Se utiliza la evaluación asistida para identificar faltantes y consultar sugerencias sobre pertinencia, especialidad y centro. Las respuestas incluyen referencias a los protocolos recuperados cuando están disponibles.
3. **Revisar la propuesta.** Se contrastan las sugerencias con la información clínica antes de decidir los pasos siguientes. La evaluación de IA aporta contexto para la revisión.
4. **Dar seguimiento.** Se informa el estado al paciente y se recogen respuestas sobre indicaciones, exámenes o citas. El prototipo contempla una aplicación Android para este canal y se verificaron las rutas correspondientes de la API.

Por ejemplo, ante una cita próxima se puede consultar si el examen indicado ya fue realizado. El equipo puede considerar la respuesta al revisar la programación. La reducción de citas perdidas es un objetivo pendiente de medición.

## Arquitectura y tecnologías

![Arquitectura general de ARPI](../../assets/arquitectura-arpi.svg)

| Componente | Tecnologías y alcance | Qué aporta |
| --- | --- | --- |
| Interfaz clínica | Next.js, React y TypeScript | Reúne registro, revisión y seguimiento de solicitudes |
| Servicios | Python, FastAPI y SQLAlchemy | Separa los flujos de la aplicación, la persistencia y los canales de acceso |
| Datos | SQLite en el prototipo | Conserva registros, estados y acciones de seguimiento |
| Evaluación asistida | Claude, Sentence Transformers y búsqueda híbrida | Aporta referencias para revisar la pertinencia de una sugerencia |
| Seguimiento móvil | Aplicación Android y API de pacientes | Permite intercambiar avisos y respuestas sobre indicaciones |

## Cómo se fundamentan las sugerencias

Se combinan dos formas de recuperar información. La búsqueda léxica permite encontrar términos y abreviaturas del dominio. La recuperación semántica ayuda cuando la consulta y el protocolo usan palabras distintas para un concepto relacionado. Los fragmentos recuperados se incorporan al contexto y se solicitan referencias para facilitar la comprobación.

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
