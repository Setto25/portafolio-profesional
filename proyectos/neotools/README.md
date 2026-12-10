# NeoTools

### Vademécum y herramientas de cálculo neonatal para Android y Windows

**Desarrollo multiplataforma** · **Flutter y Dart** · **Persistencia local con ObjectBox**

Se desarrolló una aplicación que reúne herramientas de consulta y cálculo orientadas al trabajo neonatal. Se incorporó un **vademécum con búsqueda por nombre** que organiza la información de cada medicamento en una ficha. Se comparte una base de interfaz y lógica entre Android y Windows, con persistencia local para parte del contenido.

[Propósito](#propósito) · [Funcionalidades principales](#funcionalidades-principales) · [Vademécum de medicamentos](#vademécum-de-medicamentos) · [Validación y estado](#validación-y-estado)

## Propósito

- **Apoyo a la seguridad clínica.** Se automatizan cálculos relacionados con la preparación y administración de medicamentos en recién nacidos para facilitar su verificación por el equipo de salud.
- **Disponibilidad sin conexión.** Se diseñaron las calculadoras y la consulta del catálogo para funcionar en el dispositivo. Una vez configurada la aplicación y cargado el catálogo local, se puede consultar la información almacenada sin conexión a Internet.
- **Eficiencia en la consulta.** Se reúnen calculadoras, fórmulas e información sobre preparación, administración y compatibilidad farmacológica. El buscador facilita encontrar la ficha correspondiente.

## Funcionalidades principales

| Herramienta | Función |
| --- | --- |
| Concentración de soluciones | Se calcula la concentración resultante de una preparación a partir de los datos ingresados. |
| Dilución de medicamentos | Se dispone de una herramienta de cálculo de dilución y de pasos de preparación en las fichas que los incluyen. |
| Conversión de unidades | Se realizan conversiones entre gramos, miligramos y microgramos. |
| Preparación de soluciones glucosadas | Se calculan volúmenes para preparar soluciones en distintas concentraciones. |
| Vademécum neonatal | Se filtra el catálogo por nombre y se consulta la ficha del medicamento seleccionado. |

## Vademécum de medicamentos

Se escribe el nombre completo o parcial en el buscador. Al escribir, se filtran las coincidencias en el catálogo local de ObjectBox sin distinguir mayúsculas y minúsculas. Al seleccionar un resultado, se abre la ficha con los apartados disponibles para ese medicamento.

| Apartado | Información que se presenta cuando está registrada |
| --- | --- |
| Presentaciones | Presentaciones farmacéuticas y datos de la ficha |
| Preparación | Reconstitución, dilución y pasos de preparación |
| Administración | Indicaciones de administración y duración de la infusión intravenosa cuando corresponde |
| Compatibilidades e incompatibilidades | Fluidos compatibles e incompatibles para dilución e incompatibilidades y observaciones de administración en Y |
| Monitorización | Parámetros de seguimiento durante la administración |
| Reacciones adversas | Efectos adversos descritos en la ficha |
| Referencias | Fuente bibliográfica cuando se dispone de ella |

El contenido se revisa y actualiza mediante la consulta de literatura farmacológica y fichas técnicas. En el proyecto del catálogo se utilizan herramientas en Python para normalizar la información, registrar fuentes y controlar las ediciones. Se mantiene la trazabilidad por medicamento para poder revisar en qué referencia se apoya cada actualización.

## Arquitectura y tecnologías

![Arquitectura general de NeoTools](../../assets/arquitectura-neotools.svg)

| Componente | Tecnología | Qué aporta |
| --- | --- | --- |
| Vistas y navegación | Flutter y Dart | Se comparten componentes de interfaz y lógica entre los dos destinos |
| Estado de aplicación | Provider | Se relacionan las vistas, el contenido y los valores de las herramientas |
| Persistencia | ObjectBox | Se conserva información local para consulta en la aplicación |
| Adaptación de escritorio | Gestión de ventanas | Se ajusta el comportamiento al entorno Windows |

## Decisiones técnicas

- **Código compartido entre plataformas.** Se centralizan vistas y comportamiento común. Se mantienen ajustes de escritorio en los puntos que lo requieren.
- **Persistencia en el dispositivo.** Se maneja parte de la información con ObjectBox. Esto permite desarrollar recorridos locales sin incorporar un servidor como requisito de toda consulta.
- **Trazabilidad del catálogo.** Se mantienen fuentes y cambios en el trabajo de normalización. La revisión de un contenido puede seguir su procedencia antes de incorporarlo a la distribución.

## Validación y estado

Se verificaron en GitHub la pantalla de consulta, el filtro por nombre, los campos del modelo de medicamentos y las pruebas de software relacionadas con cálculos de glucosados. Se revisó también la documentación del trabajo de actualización bibliográfica en el repositorio separado del catálogo.

La rama revisada de la app referencia un archivo de datos que se gestiona fuera de ese árbol. Queda por comprobar qué revisión del catálogo se carga en la instalación. Para reproducir el arranque en Windows se requiere además su configuración específica. La validación clínica del contenido es independiente de la comprobación del software.

## Aporte profesional

Se integró la experiencia neonatal con la organización del contenido, el diseño de interfaces y la programación de herramientas. El código, el catálogo y las reglas de cálculo permanecen en repositorios privados.

[Volver al portafolio](../../README.md)
