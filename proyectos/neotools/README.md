# NeoTools

### Herramientas de consulta y cálculo neonatal con Flutter

**Área:** desarrollo multiplataforma · **Plataformas:** Android y Windows · **Estado:** aplicación existente

NeoTools reúne herramientas de consulta y cálculo orientadas al contexto neonatal. La aplicación utiliza Flutter para compartir componentes de interfaz y lógica entre plataformas, junto con persistencia local para parte de la información.

## Problema que aborda

El trabajo neonatal utiliza referencias y cálculos que requieren una presentación clara y coherente. El proyecto explora la organización de esas herramientas en una aplicación con navegación común y adaptación a dispositivos móviles y de escritorio.

La presentación del desarrollo de software se mantiene separada de la validación clínica de sus contenidos y cálculos.

## Objetivos

- Integrar herramientas de consulta y cálculo en una interfaz común.
- Mantener una organización consistente de vistas y navegación.
- Relacionar la lógica de las herramientas con el estado de la aplicación.
- Incorporar almacenamiento local y adaptación entre plataformas.

## Componentes desarrollados

| Componente | Alcance |
| --- | --- |
| Navegación | Organización de vistas y acceso a las herramientas |
| Consulta | Componentes para presentar información de medicamentos |
| Cálculos | Lógica de herramientas, incluyendo preparación de soluciones glucosadas |
| Estado | Coordinación entre interfaz y datos mediante Provider |
| Persistencia | Almacenamiento local con ObjectBox |
| Escritorio | Adaptaciones de la aplicación para Windows |

El código también contiene pruebas relacionadas con cálculos. Su existencia representa evidencia de desarrollo y no una certificación de los resultados para uso asistencial.

## Arquitectura general

![Arquitectura general de NeoTools](../../assets/arquitectura-neotools.svg)

Las vistas de Flutter se relacionan con el estado de la aplicación. La lógica de las herramientas y la persistencia local se organizan como responsabilidades diferenciadas.

Flutter permite compartir la base de interfaz y lógica. Provider conecta las vistas con el estado y ObjectBox proporciona persistencia local. Existe además un trabajo separado de normalización y revisión del catálogo que registra sus fuentes y cambios. Su incorporación a la aplicación requiere comprobar la integración y los permisos de uso del contenido.

## Tecnologías

| Área | Tecnologías |
| --- | --- |
| Aplicación e interfaz | Flutter y Dart |
| Gestión de estado | Provider |
| Persistencia local | ObjectBox |
| Adaptación de escritorio | Herramientas de integración de ventanas |
| Destinos de desarrollo | Android y Windows |

## Aporte profesional

El desarrollo de Cristian Álamos Rojas integra conocimiento del trabajo neonatal, organización de información y programación de interfaces y herramientas.

El proyecto representa experiencia en el mantenimiento de una aplicación multiplataforma y en la relación entre presentación, lógica, estado y almacenamiento.

## Estado y limitaciones

Existe código para los dos destinos. Una instalación nueva requiere el componente de catálogo que importa la aplicación y documentar un requisito de arranque específico de Windows. Las pruebas existentes cubren parte de la lógica de cálculo.

El catálogo necesita fuentes, vigencia y permisos de redistribución verificables. Las herramientas requieren una evaluación independiente antes de atribuirles un uso clínico validado.

## Evolución prevista

- Preparación de un catálogo de demostración autorizado.
- Mejora de instrucciones de construcción y ejecución.
- Revisión de los requisitos específicos de Windows.
- Ampliación de las pruebas de cálculo con casos independientes.

## Código y ejecución

La aplicación completa se mantiene en un repositorio privado. El portafolio documenta sus componentes y estado; una distribución ejecutable requiere revisar previamente los contenidos y su configuración.

[Volver al portafolio](../../README.md)
