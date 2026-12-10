# TET-Carina

### Proyecto de título en visión computacional para radiografías neonatales

**Investigación aplicada** · **Prototipo experimental con CNN previsto** · **Factibilidad inicial superada**

Se desarrolla un proyecto de Ingeniería en Informática orientado a crear una aplicación experimental de análisis de imágenes radiográficas neonatales. Se aborda la revisión de dispositivos a partir de referencias observables en la imagen. Se toma la revisión bibliográfica como base para decidir qué requisitos debe cumplir la aplicación y cómo se podrá comprobar.

[Cómo se organiza el desarrollo](#cómo-se-organiza-el-desarrollo) · [Tecnologías y decisiones técnicas](#tecnologías-y-decisiones-técnicas) · [Validación y estado](#validación-y-estado) · [Aporte profesional](#aporte-profesional)

## Qué problema aborda

La revisión radiográfica exige identificar referencias y considerar las condiciones de adquisición y visualización de cada imagen. Una aplicación de apoyo debe presentar la información de forma comprensible para que el profesional pueda revisar el resultado en su contexto.

Se plantea una solución experimental que combine análisis de imágenes, una red convolucional y una interfaz de revisión. Se contempla una estructura que permita estudiar otros dispositivos en una etapa posterior.

## Cómo se organiza el desarrollo

| Etapa | Trabajo | Estado |
| --- | --- | --- |
| Requisitos y factibilidad | Se revisan el problema, los recursos y la disponibilidad de imágenes | Disponibilidad informada por el autor y factibilidad inicial superada |
| Fundamentación | Se estudian antecedentes de visión computacional y de evaluación de imágenes | Revisión bibliográfica y trazabilidad documentadas |
| Diseño de software | Se definen responsabilidades y se prepara el entorno de desarrollo | Arquitectura y entorno de trabajo preparados |
| Preparación y entrenamiento | Se incorporarán los recursos autorizados y se entrenará la CNN prevista | En etapas posteriores del desarrollo |
| Evaluación e integración | Se comprobará el comportamiento técnico y se integrará el resultado a la interfaz | Prevista después del entrenamiento |

La revisión de factibilidad acredita que existen recursos para continuar. La preparación, el entrenamiento y la evaluación tienen comprobaciones propias.

## Tecnologías y decisiones técnicas

| Área | Tecnología o práctica | Qué aporta |
| --- | --- | --- |
| Desarrollo | Python 3.11 y uv | Se prepara un entorno reproducible para incorporar los componentes por etapas |
| Calidad de software | pytest y Ruff | Se comprueba la infraestructura y se controla el formato y la calidad del código |
| Modelado previsto | Visión computacional y redes convolucionales | Se estudian técnicas para incorporar análisis de imágenes al prototipo |
| Documentación | Revisión bibliográfica, requisitos y trazabilidad | Se mantiene relación entre los antecedentes y las decisiones de diseño |

Se planifica una arquitectura modular para poder comprobar componentes individuales antes de evaluar la aplicación integrada. La modularidad facilita estudiar ampliaciones del proyecto, con verificaciones independientes para cada nuevo alcance.

## Validación y estado

Se comprobó la infraestructura de desarrollo. En la versión revisada, la preparación de datos, el entrenamiento de la CNN y la evaluación de inferencia siguen pendientes. Se reserva un trabajo posterior para comprobar el resultado de cada componente y su integración.

Se mantiene el carácter experimental y el alcance de validación técnica. La presentación cubre el propósito, las herramientas y el estado. Las fuentes de imágenes, las anotaciones, el diseño experimental y los resultados inéditos forman parte de la investigación privada.

## Aporte profesional

Se realiza el análisis de necesidades desde la experiencia neonatal y se traduce el problema a requisitos de software. Se aporta revisión de antecedentes, preparación del entorno y documentación técnica del desarrollo.

[Volver al portafolio](../../README.md)
