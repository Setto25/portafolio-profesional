# Monitorización neonatal

### Análisis exploratorio y preparación de series temporales fisiológicas

**Estado** · Auditoría de datos y exploración inicial de una muestra realizadas. Revisión de cobertura y huecos en preparación.

Cristian Álamos Rojas desarrolla una línea de investigación aplicada para estudiar información fisiológica neonatal y preparar herramientas de análisis. Los registros de monitorización pueden presentar períodos sin observaciones y diferencias en la forma en que se registran. Antes de entrenar un modelo, el proyecto busca entender qué parte de la información se puede comparar y qué cambios introduce la preparación de los datos.

## Flujo de trabajo

| Etapa | Qué aporta | Avance |
| --- | --- | --- |
| EDA diagnóstico | Explora registros originales para identificar valores faltantes, huecos y diferencias en la adquisición | Primera exploración ejecutada. El cuaderno de cobertura y huecos está preparado para su ejecución |
| Reglas de limpieza y prueba en una muestra | Permite probar transformaciones y revisar qué información se conserva o se pierde | Hay un ensayo de remuestreo en una muestra. La revisión de las reglas y el pipeline completo siguen en desarrollo |
| Partición y preparación reproducible | Separa pacientes entre conjuntos y aplica reglas documentadas de preparación | Implementación y pruebas de separación pendientes |
| Comprobación posterior a la limpieza | Compara la cobertura, los huecos y la distribución de los datos antes y después del procesamiento | Prevista para los conjuntos de desarrollo |
| EDA poblacional | Estudia patrones y diferencias dentro del conjunto de entrenamiento ya preparado | Previsto tras verificar el pipeline |
| Entrenamiento y evaluación | Permite comparar métodos sobre particiones definidas | Etapa posterior |

El análisis exploratorio de datos, o **EDA**, se realiza con preguntas distintas según la etapa. La primera exploración sirve para diseñar reglas de limpieza. La comprobación posterior muestra qué efecto tuvieron esas reglas. El EDA poblacional estudia patrones con el conjunto de entrenamiento preparado. El conjunto de prueba se reserva para la evaluación final.

## Herramientas y ventajas

| Tecnología | Uso en el proyecto |
| --- | --- |
| Python y pandas | Lectura, transformación y análisis de registros |
| PyArrow y Parquet | Acceso a archivos por columnas para seleccionar la información necesaria |
| DuckDB | Consultas sobre archivos Parquet para auditar datos sin cargar todos los registros en memoria |
| JupyterLab, Matplotlib y Seaborn | Exploración de muestras y comparación visual |
| uv, pytest y Ruff | Entorno reproducible, pruebas y comprobaciones de estilo |

Los cuadernos permiten inspeccionar pasos y sus salidas. Trasladar las transformaciones acordadas a módulos de Python permitirá repetirlas sobre el conjunto de desarrollo y comprobarlas con pruebas. Las redes convolucionales para series temporales forman parte de la etapa posterior de modelado.

## Aporte profesional y alcance

El trabajo reúne experiencia neonatal, auditoría de datos y diseño de un flujo reproducible de preparación y evaluación. El proyecto se encuentra en la fase de EDA diagnóstico y preparación de la limpieza. Los datos, los criterios específicos de transformación y los resultados inéditos se conservan en la documentación privada de investigación.

[Volver al portafolio](../../README.md)
